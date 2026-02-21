# X MCP Server

- This project serves the purpose of communicating AI models with various custom or external tools(calling DB etc).

- In this project I've implemented only two tools like create a post and upload it on X but the code is highly extensible to add more tools without disturbing the existing tools.

- Architecture flow can be depicted as below:
- Client/User -> MCP server -> LLM API -> calls the tool to execute (Here it is calling CreatePostOn_X)

- Used SSE(Server sent Events) for unidirectional flow of response from server to client in real time.


