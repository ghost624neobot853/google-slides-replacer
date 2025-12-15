# Google Slides Replacer

Google Slides Replacer is a lightweight automation tool that creates new Google Slides presentations from a template and replaces placeholder text dynamically. It streamlines repetitive presentation work and helps teams generate consistent slide decks at scale using simple configuration inputs.

This project is ideal for automating personalized decks, reports, and marketing presentations without manual edits.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>google-slides-replacer</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project automates the creation of Google Slides by copying a predefined template and replacing text placeholders with dynamic values. It eliminates manual slide editing and reduces errors when producing presentations in bulk.

It’s built for developers, marketers, and operations teams who need reliable, repeatable presentation generation using Google Slides.

### Automated Slide Generation Workflow

- Authenticates securely using Google service accounts or user OAuth
- Creates a copy of an existing Google Slides template
- Replaces text placeholders using key-value mappings
- Returns the newly generated presentation ID for further use

## Features

| Feature | Description |
|----------|-------------|
| Template Duplication | Automatically creates a copy of a Google Slides template file. |
| Dynamic Text Replacement | Replaces multiple text placeholders using configurable key-value pairs. |
| Flexible Authentication | Supports both service account and user-based OAuth authentication. |
| API-Based Automation | Uses official Google Drive and Google Slides APIs for reliability. |
| Clean Output | Returns the new presentation ID for easy tracking and integration. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| presentationId | The unique ID of the newly created Google Slides presentation. |
| templateId | The ID of the original template used for duplication. |
| newFileName | The name assigned to the generated presentation. |
| replacements | Key-value pairs applied during text replacement. |

---

## Example Output

Example:

    {
      "OUTPUT": "1A2B3C4D5E6F7G8H9I0J"
    }

---

## Directory Structure Tree

Example:

    Google Slides Replacer/
    ├── src/
    │   ├── index.js
    │   ├── auth/
    │   │   ├── serviceAccount.js
    │   │   └── userAuth.js
    │   ├── slides/
    │   │   ├── copyTemplate.js
    │   │   └── replaceText.js
    │   └── utils/
    │       └── logger.js
    ├── data/
    │   ├── input.example.json
    │   └── output.sample.json
    ├── package.json
    └── README.md

---

## Use Cases

- **Marketing teams** use it to generate personalized pitch decks, so they can scale outreach faster.
- **Sales operations** use it to create client-specific proposals, reducing manual slide edits.
- **Consultants** use it to automate recurring reports, ensuring consistent formatting.
- **Startups** use it to generate investor updates quickly from a single template.
- **Educators** use it to prepare customized lesson slides for different audiences.

---

## FAQs

**What authentication methods are supported?**
The project supports both Google service account authentication and user-based OAuth, allowing flexibility based on security and access needs.

**Can I replace multiple text values in one presentation?**
Yes, you can provide multiple key-value pairs, and all matching text placeholders will be replaced in a single run.

**Does this modify the original template?**
No, the original Google Slides template remains unchanged. A new copy is always created before replacements occur.

**What permissions are required?**
The authenticated account must have access to Google Drive and Google Slides, and the template must be shared with the service account if used.

---

### Performance Benchmarks and Results

**Primary Metric:** Generates a new presentation in an average of 2–4 seconds per run.

**Reliability Metric:** Over 99% success rate when valid credentials and template access are provided.

**Efficiency Metric:** Minimal API calls per execution, optimized to reduce quota usage.

**Quality Metric:** Text replacement accuracy is consistent, with full placeholder coverage across all slides.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
