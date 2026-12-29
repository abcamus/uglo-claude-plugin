# Uglo Claude Code Plugin

Connect Claude Code to 20 cloud storage services through [Uglo](https://uglohub.com)'s unified MCP gateway.

## Install

```bash
claude plugin marketplace add abcamus/uglo-claude-plugin
claude plugin install uglo@uglo
```

Or try locally without installing:

```bash
claude --plugin-dir .
```

On first use, authenticate the remote MCP server via `/mcp` and complete the Uglo OAuth consent page. A free Uglo account works with limits; connect your cloud drives at https://uglohub.com/dashboard.

## What it adds

- Remote MCP server: `https://api.uglohub.com/mcp` (Streamable HTTP, OAuth 2.1 + PKCE + dynamic client registration)
- Skill: `uglo` for cross-drive search, reading, copying and organizing files
- Commands: `/uglo:search`, `/uglo:drives`

## Supported storage

OneDrive, Google Drive, SharePoint, Dropbox, Box, Google Cloud Storage, Azure Blob, Baidu Netdisk, Aliyun Drive, Quark, S3-compatible storage, WebDAV and more.

## Links

- Website: https://uglohub.com
- Documentation: https://uglohub.com/docs/quickstart
- CLI / source: https://github.com/abcamus/uglo-client
- Issues: https://github.com/abcamus/uglo-claude-plugin/issues

## License

MIT
