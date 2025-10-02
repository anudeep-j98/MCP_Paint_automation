# MCP_Paint_automation
MCP code to automate Microsoft paint application

## Task
1. Open Microstf App
2. Draw rectangle within white box
3. Write something inside rectangle box

## Logs
```
--- Iteration 1 ---
Preparing to generate LLM response...
Starting LLM generation...
LLM generation completed
LLM Response: FUNCTION_CALL: open_paint

DEBUG: Raw function info:  open_paint
DEBUG: Split parts: ['open_paint']
DEBUG: Function name: open_paint
DEBUG: Raw parameters: []
DEBUG: Found tool: open_paint
DEBUG: Tool schema: {'properties': {}, 'title': 'open_paintArguments', 'type': 'object'}
DEBUG: Schema properties: {}
DEBUG: Final arguments: {}
DEBUG: Calling tool open_paint
DEBUG: Raw result: meta=None content=[TextContent(type='text', text='{\n  "content": [\n    {\n      "type": "text",\n      "text": "Paint opened successfully on secondary monitor and maximized",\n      "annotations": null,\n      "_meta": null\n    }\n  ]\n}', annotations=None, meta=None)] structuredContent=None isError=False
DEBUG: Result has content attribute
DEBUG: Final iteration result: ['{\n  "content": [\n    {\n      "type": "text",\n      "text": "Paint opened successfully on secondary monitor and maximized",\n      "annotations": null,\n      "_meta": null\n    }\n  ]\n}']

--- Iteration 2 ---
Preparing to generate LLM response...
Starting LLM generation...
LLM generation completed
LLM Response: FUNCTION_CALL: draw_rectangle|400|400|2200|1100

DEBUG: Raw function info:  draw_rectangle|400|400|2200|1100
DEBUG: Split parts: ['draw_rectangle', '400', '400', '2200', '1100']
DEBUG: Function name: draw_rectangle
DEBUG: Raw parameters: ['400', '400', '2200', '1100']
DEBUG: Found tool: draw_rectangle
DEBUG: Tool schema: {'properties': {'x1': {'title': 'X1', 'type': 'integer'}, 'y1': {'title': 'Y1', 'type': 'integer'}, 'x2': {'title': 'X2', 'type': 'integer'}, 'y2': {'title': 'Y2', 'type': 'integer'}}, 'required': ['x1', 'y1', 'x2', 'y2'], 'title': 'draw_rectangleArguments', 'type': 'object'}
DEBUG: Schema properties: {'x1': {'title': 'X1', 'type': 'integer'}, 'y1': {'title': 'Y1', 'type': 'integer'}, 'x2': {'title': 'X2', 'type': 'integer'}, 'y2': {'title': 'Y2', 'type': 'integer'}}
DEBUG: Converting parameter x1 with value 400 to type integer
DEBUG: Converting parameter y1 with value 400 to type integer
DEBUG: Converting parameter x2 with value 2200 to type integer
DEBUG: Converting parameter y2 with value 1100 to type integer
DEBUG: Final arguments: {'x1': 400, 'y1': 400, 'x2': 2200, 'y2': 1100}
DEBUG: Calling tool draw_rectangle
DEBUG: Raw result: meta=None content=[TextContent(type='text', text='{\n  "content": [\n    {\n      "type": "text",\n      "text": "Rectangle drawn from (400,400) to (2200,1100)",\n      "annotations": null,\n      "_meta": null\n    }\n  ]\n}', annotations=None, meta=None)] structuredContent=None isError=False
DEBUG: Result has content attribute
DEBUG: Final iteration result: ['{\n  "content": [\n    {\n      "type": "text",\n      "text": "Rectangle drawn from (400,400) to (2200,1100)",\n      "annotations": null,\n      "_meta": null\n    }\n  ]\n}']

--- Iteration 3 ---
Preparing to generate LLM response...
Starting LLM generation...
LLM generation completed
LLM Response: FUNCTION_CALL: add_text_in_paint|Automating microsoft paint

DEBUG: Raw function info:  add_text_in_paint|Automating microsoft paint
DEBUG: Split parts: ['add_text_in_paint', 'Automating microsoft paint']
DEBUG: Function name: add_text_in_paint
DEBUG: Raw parameters: ['Automating microsoft paint']
DEBUG: Found tool: add_text_in_paint
DEBUG: Tool schema: {'properties': {'text': {'title': 'Text', 'type': 'string'}}, 'required': ['text'], 'title': 'add_text_in_paintArguments', 'type': 'object'}
DEBUG: Schema properties: {'text': {'title': 'Text', 'type': 'string'}}
DEBUG: Converting parameter text with value Automating microsoft paint to type string
DEBUG: Final arguments: {'text': 'Automating microsoft paint'}
DEBUG: Calling tool add_text_in_paint
DEBUG: Raw result: meta=None content=[TextContent(type='text', text='{\n  "content": [\n    {\n      "type": "text",\n      "text": "Text:\'Automating microsoft paint\' added successfully",\n      "annotations": null,\n      "_meta": null\n    }\n  ]\n}', annotations=None, meta=None)] structuredContent=None isError=False
DEBUG: Result has content attribute
DEBUG: Final iteration result: ['{\n  "content": [\n    {\n      "type": "text",\n      "text": "Text:\'Automating microsoft paint\' added successfully",\n      "annotations": null,\n      "_meta": null\n    }\n  ]\n}']
```
