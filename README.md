# Marketing App

A Windows desktop application for managing company templates, groups, and sending bulk emails with support for CSV-based storage and file-based configuration.

## Features

- **Company Management** - Add, edit, and manage company information
- **Template Management** - Create and manage email templates with subject and body content
- **Company Groups** - Organize companies into groups
- **Send Tips** - Send bulk emails to company groups using templates
- **Email Reports** - Track sent emails with filtering and search capabilities
- **SMTP Settings** - Configure email server settings with password masking
- **Test Email** - Test SMTP configuration by sending a test email
- **File-Based Storage** - All data stored in CSV files (no database required)

## System Requirements

- Windows 7 or later
- .NET Framework 4.8 or later
- 50 MB free disk space

## Installation

### Step 1: Install .NET Framework 4.8 (if not already installed)

1. Visit: https://dotnet.microsoft.com/download/dotnet-framework/net48
2. Click "Download .NET Framework 4.8 Runtime"
3. Run the installer and follow the prompts
4. Restart your computer

### Step 2: Extract Application Files

1. Extract the MarketingApp.zip file to your desired location
   - Recommended: `C:\Program Files\MarketingApp`
2. The folder should contain:
   - `MarketingApp.exe`
   - `App.config`
   - Other supporting files

### Step 3: Launch the Application

1. Double-click `MarketingApp.exe` to start the application
2. On first launch, the application will create an `App_Data` folder with necessary configuration files
3. You will see the main launcher screen

## How to Use

### Initial Setup

#### 1. Configure SMTP Settings

1. Click **SMTP Settings** button on the main launcher
2. Fill in your email server configuration:
   - **SMTP Host** - Your email server address (e.g., mail.example.com)
   - **SMTP Port** - Mail server port (typically 587 or 465)
   - **Enable SSL/TLS** - Check if your server requires SSL/TLS
   - **SMTP Username** - Your email username
   - **SMTP Password** - Your email password
   - **From Email** - Email address emails will be sent from
   - **Timeout (sec)** - Connection timeout in seconds (default: 30)

3. **(Optional) Test Configuration**:
   - Enter a test email address in "Test Email" field
   - Click **Test Setup** to send a test email
   - Verify the test email is received

4. Click **Save** to store settings

#### 2. Add Companies

1. Click **Company Setup** on the main launcher
2. Click **Add** to create a new company entry
3. Fill in the company details:
   - Company Name
   - Point of Contact
   - Designation
   - Email address
   - Phone, Address, City, State
4. Click **Save**

#### 3. Create Email Templates

1. Click **Template Setup** on the main launcher
2. Click **Add** to create a new template
3. Fill in the template:
   - Template Name
   - Subject line
   - Email body content
4. Click **Save**

#### 4. Create Company Groups

1. Click **Company Groups Setup** on the main launcher
2. Click **Add** to create a new group
3. Enter:
   - Group Name/Code
   - Select companies to add to this group
4. Click **Save**

#### 5. Send Emails

1. Click **Send Tips** on the main launcher
2. Select a **Company Group** from the dropdown
3. Select an **Email Template** from the dropdown
4. Review the email details
5. Click **Send** to send the email to all companies in the group
6. Monitor the progress and status of each email

#### 6. View Reports

1. Click **Reports** on the main launcher
2. Select **Sent Emails** to view email history
3. Use filters to search by:
   - Date Range
   - Company
   - Email Address
   - Subject
4. Click **Search** to filter results

## Data Storage

All application data is stored in the `App_Data` folder in CSV format:

- **App_Data/Companies.csv** - Company information
- **App_Data/EmailSentLog.csv** - Log of all sent emails
- **App_Data/CompanyGroups.csv** - Company groups
- **App_Data/Templates.csv** - Email templates (body stored separately in Emails folder)
- **App_Data/SmtpSettings.txt** - SMTP configuration (plaintext)

### Backup

To backup your data:
1. Copy the entire `App_Data` folder
2. Store it in a safe location

To restore:
1. Replace the `App_Data` folder with your backup

## Troubleshooting

### "SMTP Settings not configured"
- Click **SMTP Settings** and ensure all required fields are filled
- Click **Test Setup** with a test email to verify configuration

### Emails not sending
1. Verify SMTP settings are correct (click **Test Setup**)
2. Check your email server is accessible
3. Verify email credentials are correct
4. Check firewall/antivirus isn't blocking port 587 or 465

### Application won't start
1. Verify .NET Framework 4.8 is installed
2. Run as Administrator: Right-click MarketingApp.exe → Run as administrator
3. Check that App_Data folder has read/write permissions

### Email template not showing
1. Click **Template Setup** to verify template exists
2. Refresh the dropdown by selecting a different group then back

## Security Notes

- SMTP passwords are stored as plaintext in `SmtpSettings.txt`
- Keep the `App_Data` folder secure with appropriate file permissions
- Backup your data regularly
- Never share the SmtpSettings.txt file or backup files with untrusted parties

## Support

For issues or feature requests, contact the development team or check documentation.

## License

This application is provided as-is for internal use.
