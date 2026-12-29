---
name: uglo
description: Search, read, download, upload, copy, move and organize files across cloud storage services connected to Uglo MCP (OneDrive, Google Drive, SharePoint, Dropbox, Box, Google Cloud Storage, Azure Blob, Baidu Netdisk, Aliyun Drive, Quark, S3-compatible storage, WebDAV and more). Use when the user asks about files across one or more cloud drives, or wants to copy or organize files between cloud accounts.
---

# Uglo Cloud Storage

Uglo exposes all connected cloud drives through one MCP server. Use these tools when working with cloud files.

## Workflow

1. If you do not know which drives are connected, call `list_cloud_credentials` first. Call `list_cloud_drives` when you need the available provider catalog and capabilities.
2. Use `search_all_cloud_files` for cross-drive search, or `list_cloud_files` / `search_cloud_files` for a specific drive.
3. Use `read_cloud_file` for text content and `download_cloud_file` for a download URL.
4. Before destructive or write operations (`delete_cloud_file`, `move_cloud_file`, `rename_cloud_file`, `copy_cloud_file`, `copy_cloud_file_across_drives`, `create_cloud_file`), confirm the exact source and destination with the user. Destructive tools require `confirm: true`.
5. If a tool returns `APPROVAL_REQUIRED`, tell the user to approve the request in the Uglo Dashboard, then retry the same call with the returned `details.approvalId`.
6. Never ask the user to paste API keys, OAuth tokens or cookies into the chat. Authentication is handled by the Uglo MCP connection.

## Available capabilities

- Drive discovery: `list_cloud_drives`, `list_cloud_credentials`, `get_cloud_account_info`
- Search and read: `search_all_cloud_files`, `search_cloud_files`, `list_cloud_files`, `read_cloud_file`, `download_cloud_file`
- Organization: `create_cloud_file`, `move_cloud_file`, `rename_cloud_file`, `copy_cloud_file`, `copy_cloud_file_across_drives`, `delete_cloud_file`
- Metadata and sharing: `get_cloud_metadata`, `get_cloud_quota`, `share_cloud_file`
- Uploads: `get_cloud_upload_strategy`, `get_cloud_upload_url`, `upload_cloud_file_from_path`, `request_cloud_lease`

If the Uglo MCP server is not connected, ask the user to authenticate through `/mcp` in Claude Code and complete the Uglo OAuth consent page.
