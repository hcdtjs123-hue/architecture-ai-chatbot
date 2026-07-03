# Tool Calling and Action Execution

## 1. Tool Calling Framework

```python
class Tool:
    """Base tool interface"""
    def __init__(self, name: str, description: str):
        self.name = name
        self.description = description
    
    async def execute(self, **kwargs) -> Dict:
        raise NotImplementedError

class HRISTool(Tool):
    """Fetch employee data from HRIS"""
    
    def __init__(self, hris_api_client):
        super().__init__(
            name="hris_lookup",
            description="Fetch employee data: name, department, leave balance, attendance"
        )
        self.client = hris_api_client
    
    async def execute(self, employee_id: str, action: str) -> Dict:
        """
        action: 'get_employee' | 'get_leave' | 'get_attendance'
        """
        try:
            if action == "get_employee":
                return await self.client.get_employee(employee_id)
            elif action == "get_leave":
                return await self.client.get_leave_balance(employee_id)
            elif action == "get_attendance":
                return await self.client.get_attendance(employee_id)
        except Exception as e:
            return {"error": str(e), "action": action}

class ToolRegistry:
    """Registry of available tools"""
    
    def __init__(self):
        self.tools = {}
    
    def register(self, tool: Tool):
        self.tools[tool.name] = tool
    
    def get_tool(self, tool_name: str) -> Optional[Tool]:
        return self.tools.get(tool_name)
    
    def list_tools(self) -> List[str]:
        return list(self.tools.keys())

# Initialize registry
registry = ToolRegistry()
registry.register(HRISTool(hris_client))
```

## 2. Intent-Based Tool Routing

```python
class ToolCallRouter:
    """Route queries to appropriate tools"""
    
    INTENT_TOOL_MAP = {
        "leave_balance_check": ("hris_lookup", {"action": "get_leave"}),
        "attendance_check": ("hris_lookup", {"action": "get_attendance"}),
        "employee_info": ("hris_lookup", {"action": "get_employee"}),
        "knowledge_query": None,  # Use RAG, no tool
        "form_help": None,        # Use RAG
    }
    
    async def route_and_execute(
        self,
        query: str,
        intent: str,
        user_id: str
    ) -> Dict:
        """Route query to tool if applicable"""
        
        tool_info = self.INTENT_TOOL_MAP.get(intent)
        
        if tool_info is None:
            # No tool needed; use RAG
            return {"use_tool": False}
        
        tool_name, tool_kwargs = tool_info
        tool = registry.get_tool(tool_name)
        
        if tool is None:
            log.error(f"Tool not found: {tool_name}")
            return {"error": "Tool not available"}
        
        # Add user context to kwargs
        result = await tool.execute(employee_id=user_id, **tool_kwargs)
        
        return {
            "use_tool": True,
            "tool_name": tool_name,
            "result": result
        }
```

## 3. Error Handling in Tool Calls

```python
async def execute_tool_with_fallback(
    tool: Tool,
    **kwargs
) -> Dict:
    """Execute tool with retry and fallback"""
    
    max_retries = 2
    backoff = 1
    
    for attempt in range(max_retries):
        try:
            result = await tool.execute(**kwargs)
            if "error" not in result:
                return result
        except Exception as e:
            log.error(f"Tool execution failed (attempt {attempt}): {e}")
            if attempt < max_retries - 1:
                await asyncio.sleep(backoff)
                backoff *= 2
    
    # Fallback
    return {
        "error": "Could not fetch data. Please try again later.",
        "fallback": True,
        "hint": "Check HRIS system status"
    }
```

## 4. Tool Chaining (Multi-step Actions)

```python
class ToolChain:
    """Execute multiple tools in sequence"""
    
    async def execute_chain(
        self,
        tools_sequence: List[Tuple[str, Dict]]
    ) -> Dict:
        """
        tools_sequence: [
            ("hris_lookup", {"action": "get_leave"}),
            ("hris_lookup", {"action": "get_attendance"})
        ]
        """
        
        results = {}
        
        for tool_name, kwargs in tools_sequence:
            tool = registry.get_tool(tool_name)
            result = await execute_tool_with_fallback(tool, **kwargs)
            results[tool_name] = result
            
            # Stop on error
            if "error" in result:
                log.warning(f"Tool chain stopped at {tool_name}")
                break
        
        return results
```

## 5. Tool Audit Logging

```python
class ToolCallLogger:
    async def log_tool_call(
        self,
        message_id: str,
        tool_name: str,
        tool_input: Dict,
        tool_output: Dict,
        execution_time_ms: int
    ):
        """Log all tool calls for audit"""
        
        await db.execute("""
            INSERT INTO tool_calls 
            (message_id, tool_name, tool_input, tool_output, duration_ms, created_at)
            VALUES (%s, %s, %s, %s, %s, NOW())
        """, 
        message_id,
        tool_name,
        json.dumps(tool_input),
        json.dumps(tool_output),
        execution_time_ms
        )
```

---

**Document Version:** 1.0  
**Status:** Final
