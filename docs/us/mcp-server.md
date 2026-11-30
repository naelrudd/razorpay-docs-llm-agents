> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# About Razorpay MCP Server

> Set up and use the Razorpay Model Context Protocol (MCP) server to integrate Razorpay APIs with AI tools in the United States.

Available in
🇮🇳 India
🇸🇬 Singapore
🇺🇸 United States

The Razorpay MCP Server implements the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/introduction) to provide seamless integration between Razorpay payment APIs and AI tools. This server enables AI assistants to execute Razorpay API operations, empowering developers to build AI-powered payment applications.

In the United States, you run the Razorpay MCP Server in your own environment. You set the region to `US`, and the server calls the Razorpay API host for the United States and describes amounts in USD.

### About Model Context Protocol (MCP)

The Model Context Protocol (MCP) is a standard that allows AI models to interact with external tools and services. This allows AI assistants such as Claude to perform tasks on payment platforms like Razorpay using a common connection, which helps create smart, automated payment processes.

> [accordion] Advantages
>
> * **AI-Powered Automation**: Transform payment workflows with natural language commands.
> * **Optimised Development**: Build payment applications faster with AI assistance.
> * **Real-time Operations**: Execute Razorpay API operations directly through AI assistants.
> * **Complete Control**: The server runs on your infrastructure and your API keys stay in your environment.
> * **Seamless Integration**: Works with popular AI tools like Claude Desktop and Visual Studio Code.

> [accordion] Features
>
> Transform your payment operations with AI-powered automation:
>
> * **Generate Payment Links**: Create and share Payment Links instantly with natural language commands.
> * **Access Transaction Data**: Retrieve order details, settlement information and payment status in real-time.
> * **Analyse Payment Issues**: Get intelligent insights on failed transactions and payment trends.
> * **Manage Refunds**: Create and track refunds without leaving your AI assistant.
>
> Explore [Use Cases & Examples](https://razorpay.com/docs/us/mcp-server/use-cases.md).

## Available Tools

The Razorpay MCP Server provides access to Razorpay APIs in the United States through 29 tools covering:

* **Payments**: Capture, fetch and manage payment transactions
* **Orders**: Create and manage orders
* **Payment Links**: Generate and share Payment Links
* **Refunds**: Process and track refunds
* **Settlements**: Access settlement and reconciliation data
* **Saved Payment Methods**: Fetch and revoke customer tokens

View [Complete Tools Reference](https://razorpay.com/docs/us/mcp-server/tools-reference.md).

## Get Started

1. **Set Up Prerequisites**: Install Docker, or Go and Git if you build from source.
2. **Get API Keys**: Generate [Razorpay API keys](https://razorpay.com/docs/us/payments/dashboard/account-settings/api-keys.md#generate-api-keys) from your Razorpay Dashboard.
3. **Configure Your AI Tool**: Add the MCP server configuration to Claude Desktop or Visual Studio Code. Follow the [Local MCP Server setup](https://razorpay.com/docs/us/mcp-server/local.md).
4. **Start Building**: Begin using AI-powered payment operations.
