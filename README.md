# YouTube Comment Automation Workflow

An automated n8n workflow that monitors YouTube comments and intelligently responds using AI classification.

## Overview

This workflow automatically:
- **Monitors** all comments across your YouTube channel in real-time
- **Analyzes** each comment using AI to determine its type
- **Responds** automatically to simple comments
- **Routes** complex questions for human review
- **Detects** and removes spam automatically

## Workflow Features

### Comment Classification
The AI categorizes comments into:
- **Thank You** - Simple gratitude messages
- **Keyword: Snapshot** - Requests for snapshot resources
- **Keyword: Strategy Session** - Requests for booking/consultation
- **Needs Human Response** - Complex questions requiring personal attention
- **Spam** - Promotional or inappropriate content

### Automated Actions

#### Thank You Comments
1. Waits 5 minutes (to appear more natural)
2. Sends an automated appreciation response

#### Keyword Detection
- **Snapshot requests** → Automatically replies with snapshot link
- **Strategy session requests** → Automatically replies with booking link

#### Complex Questions
1. AI composes a suggested response
2. Notifies your team via Slack with the suggested response
3. Allows human review before posting

#### Spam Comments
- Automatically deleted from your channel

## Prerequisites

Before importing this workflow, you need:

1. **n8n instance** (self-hosted or cloud)
2. **YouTube Data API v3** credentials
3. **OpenAI API** key
4. **Slack workspace** (for notifications)

## Setup Instructions

### 1. Import the Workflow

1. Open your n8n instance
2. Click on **Workflows** → **Import from File**
3. Select `youtube-comment-automation.json`
4. Click **Import**

### 2. Configure Credentials

You'll need to set up the following credentials in n8n:

#### YouTube OAuth2 API
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select an existing one
3. Enable **YouTube Data API v3**
4. Create OAuth 2.0 credentials
5. Add credentials in n8n:
   - Go to **Credentials** → **New**
   - Select **YouTube OAuth2 API**
   - Enter your Client ID and Client Secret
   - Authorize your YouTube account

#### OpenAI API
1. Get your API key from [OpenAI Platform](https://platform.openai.com/)
2. Add credentials in n8n:
   - Go to **Credentials** → **New**
   - Select **OpenAI API**
   - Enter your API key

#### Slack API
1. Create a Slack app at [Slack API](https://api.slack.com/apps)
2. Add the `chat:write` scope
3. Install the app to your workspace
4. Add credentials in n8n:
   - Go to **Credentials** → **New**
   - Select **Slack API**
   - Enter your Bot Token

### 3. Customize the Workflow

#### Update Response Messages

Edit the following nodes to customize your automated responses:

- **Auto Reply: Thanks!** - Personalize your thank you message
- **Reply with Snapshot Link** - Add your actual snapshot link
- **Reply with Booking Link** - Add your actual booking/calendar link

#### Adjust AI Prompts

You can fine-tune the AI classification and response generation by editing:
- **Basic LLM Chain** - Comment classification prompt
- **AI Compose Response** - Response generation prompt

#### Configure Trigger Schedule

The workflow runs every 5 minutes by default. To change this:
1. Open the **Schedule Trigger** node
2. Adjust the interval (e.g., every 2 minutes, every 10 minutes)

### 4. Set Environment Variables (Optional)

If you want to monitor specific videos, set:
```
YOUTUBE_VIDEO_ID=your_video_id_here
```

Or modify the **Pull last 5 comments** node to pull from all channel comments.

### 5. Test the Workflow

1. Click **Execute Workflow** to test
2. Check that comments are being pulled correctly
3. Verify AI classification is working
4. Test each branch (Thank You, Keyword, Human Response, Spam)

### 6. Activate the Workflow

Once testing is complete:
1. Click the toggle switch at the top to **Activate**
2. The workflow will now run automatically based on your schedule

## Workflow Architecture

```
Schedule Trigger (every 5 min)
    ↓
Pull last 5 comments (YouTube API)
    ↓
Filter comments (remove empty)
    ↓
AI Comment Analysis (OpenAI)
    ↓
Parse to JSON
    ↓
Switch (Route by category)
    ↓
├─ THANK_YOU → Wait 5 min → Auto Reply
├─ KEYWORD → Switch (Snapshot/Strategy) → Reply with Link
├─ NEEDS_HUMAN → AI Compose → Notify Team
└─ SPAM → Delete Comment
```

## Customization Ideas

### Add More Keywords
Extend the keyword detection to handle additional requests:
- "Template" → Send template link
- "Course" → Send course information
- "Discount" → Send promo code

### Multi-Language Support
Add language detection and respond in the commenter's language.

### Sentiment Analysis
Track positive vs. negative sentiment over time.

### Auto-Heart Comments
Automatically like certain types of comments.

### Integration with CRM
Log important comments to your CRM system.

## Troubleshooting

### Comments Not Being Pulled
- Verify YouTube API credentials are valid
- Check API quota limits in Google Cloud Console
- Ensure the video ID or channel ID is correct

### AI Classification Not Working
- Verify OpenAI API key is valid
- Check API usage limits
- Review the classification prompt for clarity

### Slack Notifications Not Sending
- Verify Slack app has `chat:write` permission
- Check that the channel name is correct
- Ensure the bot is invited to the channel

### Workflow Not Running
- Check that the workflow is activated (toggle switch)
- Verify the schedule trigger is configured correctly
- Check execution logs for errors

## Best Practices

1. **Monitor Regularly** - Check the workflow execution logs weekly
2. **Review AI Suggestions** - Periodically review the AI-generated responses to ensure quality
3. **Update Keywords** - Add new keywords as your audience requests new resources
4. **Adjust Timing** - Fine-tune the 5-minute wait time based on your engagement patterns
5. **Backup Workflow** - Export and save versions as you make changes

## API Rate Limits

Be aware of the following rate limits:
- **YouTube API**: 10,000 quota units per day (reading comments costs 1 unit each)
- **OpenAI API**: Depends on your plan (monitor usage in OpenAI dashboard)
- **Slack API**: Generally generous for bot messages

## Security Notes

- Never commit your credentials to version control
- Use environment variables for sensitive data
- Regularly rotate API keys
- Monitor for unusual activity in API usage

## Contributing

Feel free to fork this workflow and customize it for your needs. If you create improvements, consider sharing them with the community!

## License

This workflow is provided as-is for educational and commercial use.

## Support

For questions or issues:
- Check the n8n community forum
- Review n8n documentation
- Open an issue in this repository

---

**Happy Automating!** 🚀
