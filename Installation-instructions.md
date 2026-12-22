# Overview

The **Datadog plugin for Claude Code** connects the Claude Code agent to your Datadog organization through a preconfigured Datadog MCP server. Once it's installed, you can query logs, metrics, traces, dashboards, and more in the Antigravity chat.

This guide explains how to install and configure the plugin, check that it works, and fix common problems.

# Prerequisites

- A Datadog account with the [required permissions](https://docs.datadoghq.com/mcp_server/setup/?tab=claudecode#required-permissions)
- Claude Code installed

# Installation

## Step 1 - Install the plugin

In a chat, enter `/plugin install datadog@anthropic-plugin-directory`.

<img width="854" height="218" alt="image" src="https://github.com/user-attachments/assets/1d2260cb-290d-40fd-8e2a-c409f6f107ad" />

## Step 2 - Select a Datadog site

Select a Datadog site from the list then click **Save**.

<img width="759" height="224" alt="image" src="https://github.com/user-attachments/assets/d0db191e-4eb2-49dd-b08c-7e9ca473eee1" />

## Step 3 - Sign in to the Datadog MCP server

Type `/mcp` and select the `plugin:datadog:mcp` server. 

<img width="402" height="124" alt="image" src="https://github.com/user-attachments/assets/67ac9df6-1b14-4ec6-a48e-d53f24ced71b" />

Select **Authenticate**.

<img width="442" height="195" alt="image" src="https://github.com/user-attachments/assets/5b7708f2-1cff-4c33-b9cd-c1c1904a3b87" />

Complete the sign-in process in your browser, then return to Claude Code.

<img width="412" height="50" alt="image" src="https://github.com/user-attachments/assets/60f15c0d-bc3b-47d3-814a-07989fed586d" />

The Datadog plugin is ready to use.

