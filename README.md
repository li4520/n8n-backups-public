# n8n Workflows Backup

A collection of n8n workflows for personal automation, self-hosted on a VPS.

## 📂 Workflows

| Workflow | Description |
| :--- | :--- |
| **[Auto-Backup to GitHub](workflows/auto_backup_to_github.json)** | Automatically commits and pushes n8n workflows to this repository. Handles versioning and deletion of archived workflows. |
| **[Daily MTA Status](workflows/daily_mta_nyc_train_status_notifications_via_line.json)** | Checks status for NYC Subway lines (7, E, R, N) and sends alerts via LINE at 9am & 7pm. |
| **[Daily Vocabulary](workflows/daily_vocabulary___2_words_per_run.json)** | Fetches random words from a Google Sheet, enriches them with AI-generated Thai translations/examples, and notifies via LINE. |
| **[Global Error Alert](workflows/global_error_alert__gmail_.json)** | Triggered on workflow failures to send a detailed error report via Gmail. |
| **[YouTube Summary](workflows/youtube_summary_by_playlist.json)** | Generates high-signal summaries of YouTube videos in a specific playlist using AI agents. |

## 🚀 Setup

For instructions on how to set up a privacy-focused, self-hosted n8n instance using Docker and Caddy, see the **[Self-Hosted Guide](n8n_self_hosted_generic_guide.md)** included in this repository.

## 🔒 Privacy Note

This repository is public. All sensitive information (API keys, emails, names, and specific resource IDs) has been replaced with placeholders (e.g., `your_email@example.com`, `your_playlist_id`, `your_datatable_id`).

If you fork this repo:
1.  Import the workflows into your n8n instance.
2.  Update the placeholder nodes (usually `Set` or `Edit Fields` nodes) with your actual data.
3.  **Data Tables**: Some workflows use n8n Data Tables to fetch configuration values (like Sheet IDs, Emails, etc.). You can either:
    *   Create matching Data Tables in your n8n instance and update the `your_datatable_id` placeholder.
    *   **OR:** Update the nodes directly to use hardcoded values instead of table lookups.
4.  Configure your credentials in n8n.
