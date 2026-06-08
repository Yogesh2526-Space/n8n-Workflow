# n8n Workflow - AI Powered Marketing Automation

An intelligent, end-to-end marketing automation system built with **n8n** that generates complete multi-channel marketing campaigns using AI.

## 🎯 Overview

This workflow automates the entire marketing campaign creation process from product specifications to multi-platform content delivery. It eliminates hours of manual work and ensures brand consistency across all marketing channels.

## ✨ Key Features

- **AI-Powered Campaign Generation**: Uses OpenAI GPT-5-mini to create strategic marketing content
- **Multi-Channel Content**: Generates platform-specific content for:
  - Facebook Ads
  - Instagram Ads & Captions
  - LinkedIn Ads & Posts
  - Twitter/X Posts
- **Campaign Strategy**: Automatically creates:
  - Campaign themes
  - Unique selling propositions (USPs)
  - Marketing strategies
  - Marketing taglines
- **Image Prompt Generation**: Creates professional commercial image prompts for visual marketing
- **Data Persistence**: Integrates with Google Sheets for campaign tracking
- **Email Notifications**: Sends automated notifications via Gmail upon campaign completion

## 🛠️ Technology Stack

- **Workflow Engine**: n8n
- **LLM**: OpenAI GPT-5-mini via LangChain
- **Data Storage**: Google Sheets API
- **Email Service**: Gmail API
- **Integration Framework**: LangChain

## 📋 Workflow Architecture

```
Manual Trigger
    ↓
Edit Fields (Set Product Variables)
    ↓
Basic LLM Chain + OpenAI Chat Model
    ↓
Message a Model (Ad Copy Generation)
    ↓
Message a Model 1 (Social Media Content)
    ↓
Message a Model 2 (Image Prompt Generation)
    ↓
Append Row in Sheet (Save to Google Sheets)
    ↓
Send a Message (Email Notification)
```

## 🚀 Getting Started

### Prerequisites

- n8n instance (cloud or self-hosted)
- OpenAI API key with GPT-5-mini access
- Google Sheets API credentials
- Gmail API credentials

### Installation

1. **Import the Workflow**
   - In n8n, go to Workflows
   - Click "Import" and select `AI Powered marketing automation.json`

2. **Configure Credentials**
   - OpenAI API: Add your API key to the "n8n free OpenAI API credits" credential
   - Google Sheets: Connect your Google account for Sheets access
   - Gmail: Connect your Gmail account for email notifications

3. **Update Configuration**
   - Edit the `Edit Fields` node to customize:
     - `product_name`: Your product name
     - `description`: Product description
     - `target_audience`: Target audience segment
     - `brand_style`: Brand aesthetic (e.g., Premium, Casual, Professional)
   - Update the Google Sheet ID in the "Append row in sheet" node
   - Set your email address in the "Send a message" node

### Usage

1. Click "Execute Workflow" to start the campaign generation
2. The workflow will:
   - Generate strategic marketing content
   - Create platform-specific ad copy
   - Generate social media posts
   - Produce image prompts
   - Save all content to Google Sheets
   - Send a notification email

## 📊 Output Format

The workflow saves campaign data to Google Sheets with the following columns:

| Column | Description |
|--------|-------------|
| Date | Timestamp of campaign generation |
| Product Name | The product name |
| Campaign Theme | Strategic campaign theme |
| Ad Copy | Platform-specific advertising copy |
| Social Caption | Social media post content |
| Image Prompt | AI image generation prompt |
| Output | Complete workflow output |

## ⚡ Performance Benefits

- ⏱️ **Reduces campaign creation time** from hours to minutes
- 🎨 **Maintains brand consistency** across all channels
- 📈 **Improves targeting precision** with AI-driven insights
- 🔄 **Automated workflow** eliminates manual content creation
- 📊 **Centralized tracking** in Google Sheets

## 🔐 Security Considerations

- Store credentials securely in n8n's credential management
- Restrict API keys to necessary scopes only
- Use OAuth2 for Google Sheets and Gmail integration
- Regularly rotate API keys

## 📝 Example Use Case

**Product**: Smart Water Bottle
**Target Audience**: Fitness Enthusiasts
**Brand Style**: Premium

**Generated Output**:
- Campaign Theme: "Hydration Intelligence"
- Ad Copy for Facebook/Instagram/LinkedIn
- Social media captions with trending hashtags
- Professional image prompt for e-commerce photography

## 🤝 Contributing

Feel free to fork this workflow and customize it for your specific needs:
- Add more LLM nodes for additional content types
- Integrate with other platforms (Slack, Discord, etc.)
- Add scheduling for automated campaign runs
- Expand to multiple product variants

## 📄 License

This workflow is provided as-is for marketing automation purposes.

## 💬 Support

For issues or questions:
- Check the n8n documentation: [n8n Docs](https://docs.n8n.io)
- Review OpenAI API docs: [OpenAI Documentation](https://platform.openai.com/docs)
- Contact: yogeshyoki03@gmail.com

---

**Created with ❤️ by Yogesh2526-Space**

*Automate your marketing, amplify your reach, accelerate your growth.*
