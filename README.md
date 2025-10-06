# n8n Gmail SMTP Integration Guide

## Overview
This guide explains how to configure n8n to send emails using your Gmail account with an App Password.

**Tutorial reference:** [YouTube Tutorial](https://www.youtube.com/watch?v=cVPD2AFlLIs)

## Setting Up Gmail with n8n
This guide explains how to use a Gmail account instead of the QQ email shown in the referenced video.

### Step 1: Enable 2-Step Verification
1. Go to your Google Account: https://myaccount.google.com/
2. Navigate to Security
3. Enable 2-Step Verification if not already enabled

### Step 2: Generate an App Password
1. Go to https://myaccount.google.com/apppasswords
2. Select app: Choose Mail
3. Select device: Choose Other (Custom name) and type "n8n"
4. Click Generate
5. Google will show you a 16-character password (e.g., abcd efgh ijkl mnop)
6. Copy this password - you won't see it again

### Step 3: Configure n8n Email Node
In your n8n Send Email node:

**SMTP Settings:**
- SMTP Host: smtp.gmail.com
- SMTP Port: 465 (SSL) 
- User: your full Gmail address (e.g., yourname@gmail.com)
- Password: The 16-character app password (without spaces)

**Connection Security:**
- Use SSL/TLS for port 465
- Use STARTTLS for port 587

**Example Configuration:**
```
Host: smtp.gmail.com
Port: 465
User: yourname@gmail.com
Password: abcdefghijklmnop  (your app password)
Security: SSL/TLS
```

## Enhancing Email Content
You can enhance the visual presentation of your emails by converting Markdown to HTML:
- Use a Markdown node for content creation
- Connect it to a Code node that formats the text as HTML before sending

The image below shows an example of this workflow:

![Email workflow with HTML formatting](image.png)
