# Configurable Reports - User Documentation (AI Generated)

## Overview

Configurable Reports is a Moodle block that allows you to create fully customizable reports based on course data, user data, or custom SQL queries. It provides a flexible interface to define columns, filters, conditions, calculations, sorting, and permissions for each report.

Full documentation and tutorials are available on the Moodle Docs site:

- http://docs.moodle.org/en/blocks/configurable_reports/
- http://moodle.org/mod/data/view.php?d=13&rid=4283
  
【F:README.txt†L3-L5】

## Version & Requirements

- **Plugin release**: 4.1.0
- **Minimum Moodle version**: 3.4
- **Tested on Moodle versions**: 4.0, 4.1
  
【F:version.php†L30-L36】

## Installation

1. Upload the `block_configurable_reports` folder into your Moodle site's `blocks/` directory.
2. Log in as an administrator and visit **Site administration > Notifications** to trigger the installation process.
3. Configure the plugin under **Site administration > Plugins > Blocks > Configurable Reports** as needed.

## Adding the Block

To place the block on a course page or dashboard:

1. Turn editing on in the course or dashboard.
2. In the **Add a block** menu, select **Configurable Reports**.

## Creating & Managing Reports

Navigate to the block and click **Manage reports** to create a new report:

1. Click **Add report** and choose the report type:
   - **Courses report**: Predefined report on course data.
   - **Users report**: Predefined report on user enrolments.
   - **SQL report**: Custom SQL query report (requires proper permissions and database settings).
2. Give your report a title and description.
3. Use the tabs to configure:
   - **Columns**: Select which data fields or expressions appear as columns.
   - **Filters**: Add interactive filters (e.g., course, user, date) to narrow results.
   - **Conditions**: Define conditional logic expressions for advanced filtering.
   - **Calculations**: Apply summary calculations (sum, average, percentage) on numeric columns.
   - **Ordering**: Set default sort order for the report.
   - **Permissions**: Control which roles or users can view or manage each report.
   - **Plot**: Define graphs (pie, bar) based on report columns.

## Viewing & Exporting Reports

After saving, click **View report** to see live data. You can also export results:

- CSV, XLS, ODS, SYLK, JSON formats.
- Print-friendly view and embed link for HTML blocks.

## Scheduling Reports (Cron)

For SQL reports, you can schedule daily execution via the **Auto run daily** (cron) setting. Ensure your site's cron is configured to run regularly.

## Permissions & Security

The following capabilities control access:

- `configurable_reports:addinstance` – Add the block to a page.
- `configurable_reports:manageownreports` – Create and edit reports owned by you.
- `configurable_reports:managereports` – Manage all reports.
- `configurable_reports:managesqlreports` – Manage SQL-based reports.
- `configurable_reports:viewreports` – View report results.

Be cautious with SQL reports; configure the **Enable SQL security** setting to restrict execution of unsafe queries.

## Additional Resources

- Moodle community forum: https://moodle.org/mod/forum/view.php?id=46
- Issue tracker & contributions: https://github.com/Lesterhuis-Training-en-Consultancy/moodle-block_configurablereports

