# GitHub Connector Capabilities

The GitHub connector provides a powerful and flexible way to interact with GitHub directly from the command line. It allows for a wide range of operations, from basic repository management to advanced data retrieval and workflow automation. This document provides a summary of its key capabilities, demonstrated with examples of data fetched during this session.

## 1. Authentication and Setup

The connector is pre-authenticated and ready to use. You can easily verify your identity and check the connection status.

**Example: Checking Authentication Status**

```
$ gh auth status
github.com
  ✓ Logged in to github.com account balyk-den-cpu (GH_TOKEN)
  - Active account: true
  - Git operations protocol: https
```

## 2. Core GitHub Features

The connector provides access to all the core features of GitHub, allowing you to manage your repositories, issues, pull requests, and more.

### Repository Management

You can list, view, and clone repositories with simple commands.

**Example: Listing Your Repositories**

```
$ gh repo list --limit 10
Showing 4 of 4 repositories in @balyk-den-cpu
NAME                     DESCRIPTION           INFO          UPDATED
balyk-den-cpu/mail                             public        about 6 minutes ago
balyk-den-cpu/webpro...                        public        about 9 hours ago
balyk-den-cpu/DeepRe...  Tongyi Deep Resea...  public, fork  about 8 days ago
balyk-den-cpu/-                                public        about 11 days ago
```

### Searching

The connector includes powerful search capabilities to find repositories, issues, and pull requests across all of GitHub.

**Example: Searching for Repositories**

```
$ gh search repos --language=python --sort=stars --limit=5 "machine learning"
Showing 5 of 170761 repositories
NAME                     DESCRIPTION            VISIBILITY  UPDATED
huggingface/transfor...  🤗 Transformers: t...  public      about 7 minutes ago
fighting41love/funNLP    中英文敏感词、语言...  public      about 1 hour ago
josephmisiti/awesome...  A curated list of ...  public      about 1 hour ago
scikit-learn/scikit-...  scikit-learn: mach...  public      about 10 minutes ago
gradio-app/gradio        Build and share de...  public      about 35 minutes ago
```

### Issues and Pull Requests

You can search for and manage issues and pull requests in any repository.

**Example: Searching for Issues**

```
$ gh search issues --repo=microsoft/vscode --state=open --limit=3 "performance"
Showing 3 of 534 issues
REPO              ID       TITLE              LABELS            UPDATED
microsoft/vscode  #265766  Slow Performance                     about 18 days...
microsoft/vscode  #268622  Performance Is...  triage-needed...  about 17 hour...
microsoft/vscode  #268134  Very bad perfo...  triage-needed     about 3 days ago
```

## 3. Advanced Features

Beyond the basics, the connector offers advanced features for more complex workflows.

### GitHub API Access

You can use the `gh api` command to make authenticated requests to the GitHub API, allowing you to retrieve almost any data you need.

**Example: Fetching Repository Contributor Stats**

```
$ gh api repos/microsoft/vscode/stats/contributors --jq ".[0:3] | .[] | {author: .author.login, contributions: .total}"
{
  "author": "tanhakabir",
  "contributions": 25
}
{
  "author": "kamranayub",
  "contributions": 26
}
{
  "author": "chrispat",
  "contributions": 26
}
```

### Releases and Workflows

You can manage releases and interact with GitHub Actions workflows.

**Example: Listing Repository Releases**

```
$ gh release list --repo=nodejs/node --limit=5
TITLE                                        TYPE    TAG NAME  PUBLISHED
2025-09-25, Version 24.9.0 (Current), @t...  Latest  v24.9.0   about 2 days ago
2025-09-24, Version 22.20.0 'Jod' (LTS),...          v22.20.0  about 3 days ago
2025-09-10, Version 24.8.0 (Current), @t...          v24.8.0   about 17 days ago
2025-09-03, Version 20.19.5 'Iron' (LTS)...          v20.19.5  about 24 days ago
2025-08-28, Version 22.19.0 'Jod' (LTS),...          v22.19.0  about 1 month ago
```

## 4. Other Capabilities

The GitHub connector also supports managing gists, organizations, and more, providing a comprehensive tool for all your GitHub needs.

**Example: Getting Organization Information**

```
$ gh api orgs/microsoft --jq '{name: .name, description: .description, public_repos: .public_repos, followers: .followers}'
{
  "description": "Open source projects and samples from Microsoft",
  "followers": 103501,
  "name": "Microsoft",
  "public_repos": 7157
}
```

This summary provides a brief overview of the GitHub connector's capabilities. For more detailed information, you can always use the `--help` flag with any command (e.g., `gh repo --help`).

