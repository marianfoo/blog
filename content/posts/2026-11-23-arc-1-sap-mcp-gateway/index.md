---
title: "ARC-1 behind SAP’s MCP Gateway, a step toward the North Star architecture"
date: 2026-12-03T05:10:53+01:00
draft: false
description: "I tested twelve ARC-1 tools through SAP’s MCP Gateway, traced a class read to my ABAP user, and looked at SAP’s plans for external MCP servers."
tags: ["arc-1", "mcp", "sap-integration-suite", "abap", "principal-propagation"]
categories: ["projects"]
author: "Marian Zeis"
showToc: false
cover:
  image: "images/arc-1-gateway-type-cover.jpg"
  alt: "ARC-1 behind SAP’s MCP Gateway. A step toward the North Star architecture."
  relative: true
images: ["images/arc-1-gateway-type-cover.jpg"]
---

Could I put SAP Integration Suite’s MCP Gateway in front of ARC-1 and still see my own user in ABAP? On my system, yes. I read a class from VS Code and found the request under my own account in ABAP.

I did most of the research and testing with AI. I may have missed a setting, especially in the gateway setup. I’ve shared the steps and results so someone with a different tenant can try it and tell me what I missed. [My test notes](https://github.com/arc-mcp/arc-1/blob/main/docs/research/sap-mcp-gateway-retest.md)

One source I used was Holger Bruchelt’s series on connecting Microsoft Copilot Studio to SAP. Part 4 follows the signed-in user through Cloud Connector into an on-premise ABAP system. Thanks, Holger. That backend check was exactly what I needed for my own test. [Holger’s principal propagation walkthrough](https://github.com/hobru/sap-mcp-gateway-copilot-studio/blob/c31f5f34e26b96546c3982b6b91daa5b09e977d3/guides/04-principal-propagation.md)

## Getting the gateway to see ARC-1

Holger’s example exposes a Business Partner API as MCP tools. In my case the tools already existed. ARC-1 is an open source MCP server for ABAP development, and I had it running on Cloud Foundry. In Integration Suite I chose **Remote MCP Servers** to bring those tools into the gateway. [SAP’s remote MCP server guide](https://help.sap.com/docs/SAP_INTEGRATION_SUITE/9519789d5664487f8b9cd89eba514477/742216d01dfd4c58ab22090068216638.html)

{{< figure src="images/sap-third-party-mcp-access.svg" link="images/sap-third-party-mcp-access.svg" alt="SAP reference architecture showing AI agents and clients, the MCP Gateway in SAP Integration Suite, third-party MCP servers, and SAP backends." caption="Third-Party MCP Access to SAP Solutions, from the SAP Architecture Center." >}}

**Where does ARC-1 fit?** In SAP’s diagram, look for **AI Agents & Clients**, **MCP Gateway** and **MCP Server**. In my test, VS Code was the client. SAP Integration Suite provided the gateway. ARC-1 filled the remote MCP server role and ran in my BTP subaccount. [SAP’s architecture diagram and explanation](https://architecture.learning.sap.com/docs/ref-arch/137800)

**VS Code → SAP MCP Gateway → ARC-1 on Cloud Foundry** → BTP Connectivity → Cloud Connector → ABAP client 001.

I got stuck one step earlier, when the gateway needed to discover which tools ARC-1 offered. In my Free tenant, the destination I’d configured to carry my user identity showed up under **Runtime**. I couldn’t select it under **Discovery**.

What worked for me was a second destination pointing to a small catalog. The catalog could list ARC-1’s tool definitions. When I actually called a tool from VS Code, the gateway used the runtime destination (`OAuth2JWTBearer`) to call ARC-1 as me. [Discovery and runtime setup](https://github.com/arc-mcp/arc-1/blob/main/docs/research/sap-mcp-gateway-retest.md#reopen-the-free-pilot)

## Which user actually read the class?

In VS Code I invoked ARC-1’s `SAPRead` tool for `CL_ABAP_CHAR_UTILITIES`. The editor returned the class declaration. To check principal propagation, I needed one more piece of information. Which account had ABAP used to read it?

ARC-1’s audit log gave me the class name and the time. In SAP transaction **STAD**, the workload statistics showed four matching HTTP requests in that window. All four carried my mapped ABAP user in client 001. [Backend identity check](https://github.com/arc-mcp/arc-1/blob/main/docs/research/sap-mcp-gateway-retest.md#v1101-twelve-tool-retest)

With ARC-1 1.10.1, VS Code discovered all twelve standard tools. I called each through the editor’s tool API with a read-only connection. [Results for all twelve tools](https://github.com/arc-mcp/arc-1/blob/main/docs/research/sap-mcp-gateway-retest.md#v1101-twelve-tool-retest)

- Eight worked on the first try, including the class read.
- Listing abapGit repositories worked after I asked ARC-1 to check which features the backend supported.
- ARC-1 declined the other three calls because they required data or write permissions.

## What would make this easier to set up?

The extra piece I’d most like to drop is my copy of the tool catalog. When an ARC-1 tool changes, I have to update that copy before I can synchronize the gateway. SAP already provides a **Synchronize** action that reads changes from the configured source. If discovery could read the definitions straight from my protected ARC-1 endpoint, I’d have one less thing to maintain. [How SAP synchronizes remote tools](https://github.com/SAP-docs/btp-integration-suite/blob/main/docs/ISuite_Integrations_APIs/synchronize-remote-mcp-server-changes-87ec798.md)

SAP’s editor lets you choose separate destinations for discovery and runtime. What I’d find helpful is a worked example showing which credential the gateway can use to list tools before a developer signs in. Tool calls could keep using the runtime destination that already passes the developer’s identity to ARC-1. [SAP’s destination settings for remote MCP servers](https://help.sap.com/docs/integration-suite/isuite-integrations-and-apis/govern-and-manage-mcp-server-created-by-connecting-to-remote-or-third-paty-mcp-servers?locale=en-US)

For principal propagation, the detail I’d put at the top of that example is **which system each destination calls**. My gateway called ARC-1 on Cloud Foundry, so that destination used `OAuth2JWTBearer`. ARC-1 then used an on-premise destination with `PrincipalPropagation` to reach ABAP through Cloud Connector. Knowing where each setting belongs would have saved me some searching. [ARC-1’s principal propagation guide](https://docs.arc-1-mcp.com/principal-propagation-setup/)

SAP’s Q4 roadmap post also lists broader principal propagation support, including OAuth2SAMLBearer token exchange. For teams running several external MCP servers, SAP is targeting Q2 2027 for federation so their tools can be exposed through one gateway endpoint. [SAP’s Q4 Integration Suite roadmap](https://community.sap.com/t5/integration-blog-posts/sap-integration-suite-roadmap-q4-2026-what-s-new-and-what-s-next/ba-p/14524370)

If you’ve pointed discovery straight at a protected MCP server and kept per-user sign-in for tool calls, I’d love to hear which destination settings worked for you.
