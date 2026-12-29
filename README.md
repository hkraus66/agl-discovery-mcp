# Agile Growth Labs Discovery MCP

Agile Growth Labs Discovery MCP is a public, zero-authentication Streamable HTTP MCP server from Agile Growth Labs. It gives Claude and other AI assistants 6 read-only tools for planning client work. It is for consultants, client-serving businesses, and marketing and operations teams.

## Links in tool results

The tools do not add booking links or sales offers to their results. They return only links related to the requested information:

- `search_ai_workflow_tools` links to the matching AI tools and to the directory at https://agilegrowthlabs.com/directory.
- `calculate_ai_context_tax` links to the same calculator at https://agilegrowthlabs.com/tools/ai-context-tax-calculator.
- `calculate_client_capacity` links to the same calculator at https://agilegrowthlabs.com/tools/client-capacity-calculator.
- `get_agl_verified_results` links to the proof page at https://agilegrowthlabs.com/proof.
- `get_ai_os_setup_guide` links to The AGL AI Operating System setup page at https://agilegrowthlabs.com/ai-os and includes this server's connection address, https://connect.agilegrowthlabs.com/discovery.
- `run_ai_workflow_diagnostic` links to the same diagnostic at https://agilegrowthlabs.com/tools/ai-workflow-diagnostic.

## Tools

1. `search_ai_workflow_tools` searches a curated directory of AI workflow tools by keyword and category.
2. `calculate_ai_context_tax` estimates the weekly hours and annual cost lost when a team re-explains client context across separate AI chats.
3. `calculate_client_capacity` estimates how many active client accounts a team can handle and shows prep-time reduction scenarios.
4. `get_agl_verified_results` returns published Agile Growth Labs client results with links to the proof page.
5. `get_ai_os_setup_guide` returns setup steps for The AGL AI Operating System for Claude, ChatGPT, Grok, Manus and other AI platforms.
6. `run_ai_workflow_diagnostic` returns a workflow waste score, estimated hours and cost lost, and a 30-day fix list.

## Connection

- Server URL: `https://connect.agilegrowthlabs.com/discovery`
- Transport: Streamable HTTP
- Authentication: none
- Access: all tools are read-only and public. They cannot change data, send messages, or access a private workspace. Calculations are estimates based on the information you provide.

## Links

- Documentation: https://agilegrowthlabs.com/for-agents
- The AGL AI Operating System: https://agilegrowthlabs.com/ai-os
- Privacy policy: https://agilegrowthlabs.com/privacy
- Source and metadata: https://github.com/hkraus66/agl-discovery-mcp

## License

MIT
