# n8n Workflow Templates

![Automation Icon](assets/automation-icon.png)

A collection of useful n8n workflow templates for common automation tasks. Import these JSON files directly into your n8n instance to get started quickly.

![Workflow Diagram](assets/workflow-diagram.png)

## Features

- Pre-built workflows for popular automation scenarios
- Easy to customize and extend
- Covers triggers, integrations, and notifications

## Available Workflows

### Communication & Notifications

| Workflow | Description |
|----------|-------------|
| [HTTP Request to Email](http-request-email.json) | Fetch data from any API and email the results |
| [Weather Daily Notification](weather-notification.json) | Get daily weather updates via email |
| [Calendar Reminder](calendar-reminder.json) | Get reminded 15 minutes before meetings |
| [Slack File Notification](slack-file-notification.json) | Notify Slack when new files are uploaded |

### Integrations

| Workflow | Description |
|----------|-------------|
| [GitHub Issue to Slack](github-issue-to-slack.json) | Post new GitHub issues to Slack |
| [Form to Google Sheets](form-submit-sheets.json) | Save webhook form submissions to Sheets |
| [Notion to Sheets Sync](notion-sheets-sync.json) | Sync Notion database to Google Sheets |
| [Todoist Task Sync](todoist-sync.json) | Sync Todoist tasks and email updates |

### Monitoring & Alerts

| Workflow | Description |
|----------|-------------|
| [RSS Feed Monitor](rss-feed-monitor.json) | Monitor RSS feeds and post new items to Slack |
| [Price Drop Alert](price-drop-alert.json) | Monitor product prices and send email alerts |
| [Discord Bot](discord-bot.json) | Simple Discord bot with auto-replies |

### Scheduling & Automation

| Workflow | Description |
|----------|-------------|
| [Scheduled Cron Job](scheduled-cron.json) | Basic scheduled workflow template |
| [Database Backup](database-backup.json) | Backup database to AWS S3 daily |

## Getting Started

### Prerequisites

- [n8n](https://n8n.io/) self-hosted or cloud instance
- Required credentials (Gmail, Google Sheets, Slack, etc.)

### Importing Workflows

1. Open your n8n instance
2. Click the "+" button → "Import from File"
3. Select a JSON file from this repository
4. Configure your credentials
5. Customize the workflow as needed

### Configuration

Each workflow may require:
- **Credentials**: Set up in n8n Credentials (OAuth2, API tokens, etc.)
- **Parameters**: Update URLs, email addresses, sheet IDs, etc.
- **Triggers**: Adjust cron schedules to your needs

## Integrations Supported

![Integrations](assets/integrations-badge.png)

- Gmail / Google Email
- Google Sheets
- Google Calendar
- Slack
- Discord
- Notion
- Todoist
- FTP/SFTP
- AWS S3
- MySQL
- GitHub
- RSS Feeds
- HTTP Requests

## Contributing

Feel free to submit pull requests with new workflow templates!

## License

MIT License - Use these workflows however you'd like.

## Resources

- [n8n Documentation](https://docs.n8n.io/)
- [n8n Community](https://community.n8n.io/)
- [n8n Expression Cheat Sheet](https://docs.n8n.io/code/expressions/)
