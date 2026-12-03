# GitHub Shopify Apps & E-Commerce Tools Radar API — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://api.github.com/search/repositories?q=shopify+app+OR+ecommerce+scraper&sort=stars&order=desc&per_page=30` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/github-shopify-apps-ecosystem
- **Apify Actor ID:** `furkan_orbeyi/github-shopify-apps-ecosystem`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-github-shopify-apps-ecosystem": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/github-shopify-apps-ecosystem"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "id": 89712670,
  "node_id": "MDEwOlJlcG9zaXRvcnk4OTcxMjY3MA==",
  "name": "shopify-scraper",
  "full_name": "lagenar/shopify-scraper",
  "private": false,
  "owner": {
    "login": "lagenar",
    "id": 38682,
    "node_id": "MDQ6VXNlcjM4Njgy",
    "avatar_url": "https://avatars.githubusercontent.com/u/38682?v=4",
    "gravatar_id": "",
    "url": "https://api.github.com/users/lagenar",
    "html_url": "https://github.com/lagenar",
    "followers_url": "https://api.github.com/users/lagenar/followers",
    "following_url": "https://api.github.com/users/lagenar/following{/other_user}",
    "gists_url": "https://api.github.com/users/lagenar/gists{/gist_id}",
    "starred_url": "https://api.github.com/users/lagenar/starred{/owner}{/repo}",
    "subscriptions_url": "https://api.github.com/users/lagenar/subscriptions",
    "organizations_url": "https://api.github.com/users/lagenar/orgs",
    "repos_url": "https://api.github.com/users/lagenar/repos",
    "events_url": "https://api.github.com/users/lagenar/events{/privacy}",
    "received_events_url": "https://api.github.com/users/lagenar/received_events",
    "type": "User",
    "user_view_type": "public",
    "site_admin": false
  },
  "html_url": "https://github.com/lagenar/shopify-scraper",
  "description": "Simple scraper to extract all products from shopify sites",
  "fork": false,
  "url": "https://api.github.com/repos/lagenar/shopify-scraper",
  "forks_url": "https://api.github.com/repos/lagenar/shopify-scraper/forks",
  "keys_url": "https://api.github.com/repos/lagenar/shopify-scraper/keys{/key_id}",
  "collaborators_url": "https://api.github.com/repos/lagenar/shopify-scraper/collaborators{/collaborator}",
  "teams_url": "https://api.github.com/repos/lagenar/shopify-scraper/teams",
  "hooks_url": "https://api.github.com/repos/lagenar/shopify-scraper/hooks",
  "issue_events_url": "https://api.github.com/repos/lagenar/shopify-scraper/issues/events{/number}",
  "events_url": "https://api.github.com/repos/lagenar/shopify-scraper/events",
  "assignees_url": "https://api.github.com/repos/lagenar/shopify-scraper/assignees{/user}",
  "branches_url": "https://api.github.com/repos/lagenar/shopify-scraper/branches{/branch}",
  "tags_url": "https://api.github.com/repos/lagenar/shopify-scraper/tags",
  "blobs_url": "https://api.github.com/repos/lagenar/shopify-scraper/git/blobs{/sha}",
  "git_tags_url": "https://api.github.com/repos/lagenar/shopify-scraper/git/tags{/sha}",
  "git_refs_url": "https://api.github.com/repos/lagenar/shopify-scraper/git/refs{/sha}",
  "trees_url": "https://api.github.com/repos/lagenar/shopify-scraper/git/trees{/sha}",
  "statuses_url": "https://api.github.com/repos/lagenar/shopify-scraper/statuses/{sha}",
  "languages_url": "https://api.github.com/repos/lagenar/shopify-scraper/languages",
  "stargazers_url": "https://api.github.com/repos/lagenar/shopify-scraper/stargazers",
  "contributors_url": "https://api.github.com/repos/lagenar/shopify-scraper/contributors",
  "subscribers_url": "https://api.github.com/repos/lagenar/shopify-scraper/subscribers",
  "subscription_url": "https://api.github.com/repos/lagenar/shopify-scraper/subscription",
  "commits_url": "https://api.github.com/repos/lagenar/shopify-scraper/commits{/sha}",
  "git_commits_url": "https://api.github.com/repos/lagenar/shopify-scraper/git/commits{/sha}",
  "comments_url": "https://api.github.com/repos/lagenar/shopify-scraper/comments{/number}",
  "issue_comment_url": "https://api.github.com/repos/lagenar/shopify-scraper/issues/comments{/number}",
  "contents_url": "https://api.github.com/repos/lagenar/shopify-scraper/contents/{+path}",
  "compare_url": "https://api.github.com/repos/lagenar/shopify-scraper/compare/{base}...{head}",
  "merges_url": "https://api.github.com/repos/lagenar/shopify-scraper/merges",
  "archive_url": "https://api.github.com/repos/lagenar/shopify-scraper/{archive_format}{/ref}",
  "downloads_url": "https://api.github.com/repos/lagenar/shopify-scraper/downloads",
  "issues_url": "https://api.github.com/repos/lagenar/shopify-scraper/issues{/number}",
  "pulls_url": "https://api.github.com/repos/lagenar/shopify-scraper/pulls{/number}",
  "milestones_url": "https://api.github.com/repos/lagenar/shopify-scraper/milestones{/number}",
  "notifications_url": "https://api.github.com/repos/lagenar/shopify-scraper/notifications{?since,all,participating}",
  "labels_url": "https://api.github.com/repos/lagenar/shopify-scraper/labels{/name}",
  "releases_url": "https://api.github.com/repos/lagenar/shopify-scraper/releases{/id}",
  "deployments_url": "https://api.github.com/repos/lagenar/shopify-scraper/deployments",
  "created_at": "2017-04-28T14:14:53Z",
  "updated_at": "2026-11-24T12:39:20Z",
  "pushed_at": "2023-09-20T10:55:58Z",
  "git_url": "git://github.com/lagenar/shopify-scraper.git",
  "ssh_url": "git@github.com:lagenar/shopify-scraper.git",
  "clone_url": "https://github.com/lagenar/shopify-scraper.git",
  "svn_url": "https://github.com/lagenar/shopify-scraper",
  "homepage": null,
  "size": 9,
  "stargazers_count": 177,
  "watchers_count": 177,
  "language": "Python",
  "has_issues": true,
  "has_projects": true,
  "has_downloads": false,
  "has_wiki": true,
  "has_pages": false,
  "has_discussions": false,
  "forks_count": 67,
  "mirror_url": null,
  "archived": false,
  "disabled": false,
  "open_issues_count": 12,
  "license": {
    "key": "apache-2.0",
    "name": "Apache License 2.0",
    "spdx_id": "Apache-2.0",
    "url": "https://api.github.com/licenses/apache-2.0",
    "node_id": "MDc6TGljZW5zZTI="
  },
  "allow_forking": true,
  "is_template": false,
  "web_commit_signoff_required": false,
  "has_pull_requests": true,
  "pull_request_creation_policy": "all",
  "topics": [],
  "visibility": "public",
  "forks": 67,
  "open_issues": 12,
  "watchers": 177,
  "default_branch": "master",
  "score": 1,
  "_sourceUrl": "https://api.github.com/search/repositories?q=shopify+app+OR+ecommerce+scraper&sort=stars&order=desc&per_page=30",
  "_extractedAt": "2026-12-03T19:44:10.925Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~github-shopify-apps-ecosystem/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
