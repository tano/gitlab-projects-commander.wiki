Welcome to the gitlab-projects-commander wiki!

# Architecture
## Technologies
- Koin framework fo DI (https://github.com/InsertKoinIO/koin)
- CLI KT for manage commands https://ajalt.github.io/clikt/
## Component Responsibilities
* GitLabService - API for different operations with GitLab 
* UserNotifier - services for giving to user information on progress of operations with GitLab
* FileSystem - API for operations with local file system of npc cli user
* Command - Interface for wrapping command from user with all needed details, it's implementations managing logic needed to execute user commands.