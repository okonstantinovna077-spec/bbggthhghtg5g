# GitHub User Finder

## ?? Author
[Denis Krugov]

## ?? Description
A lightweight GUI application built with Python (Tkinter) that allows you to search for GitHub users via the official GitHub REST API. It displays search results in a scrollable list and provides the ability to save favorite accounts to a local `favorites.json` file for quick access later.

## ?? GitHub API Usage
- **Endpoint**: `GET https://api.github.com/search/users?q={query}&per_page=10`
- **Authentication**: Works without authentication by default. 
- **Rate Limits**: 10 requests per minute for unauthenticated clients. If exceeded, the API returns `403 Forbidden`.
- **Token Support**: To increase rate limits, you can modify the `requests.get()` call in `main.py` to include:
  ```python
  headers = {"Authorization": "token <YOUR_GITHUB_PERSONAL_ACCESS_TOKEN>"}
  requests.get(url, headers=headers, timeout=10)