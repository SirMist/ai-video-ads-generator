[AI Video Ads Generator](https://apify.com/peaceful_pushpins/ai-video-ads-generator?fpr=data)

# 🎬 AI Video Ads Generator

This actor generates **AI-powered video ads** for your products, brands, or services. You can create professional-quality videos for social media platforms like **Instagram, TikTok, YouTube, and Facebook** in minutes.

It supports **1–3 video variants per run**, customizable according to your product, audience, ad goal, brand tone, and visual style. Instead of a single model, you can now select from a curated list of industry-leading AI models categorized into **Basic**, **Standard**, and **Premium tiers**.

Whether you need a quick draft using **Wan 2.2**, high-performance social media clips via **Sora 2** or **Kling**, or cinematic-grade production with **Google Veo 3.0**, this Actor scales to meet your budget and quality requirements.

---

## 🆕 Version 0.2: The Multi-Model Update

Version 0.2 marks a significant upgrade in flexibility, quality, and cost-efficiency. We’ve moved beyond a single model to give you access to the entire landscape of 2026’s top AI video generators.

### 🚀 Key Improvements

- **Multi-Model Ecosystem:** Choose your "AI Brain." We’ve integrated **world-class models**, including OpenAI Sora 2 Pro, Google Veo 3.0, Kling 2.1 Master, and Seedance 1.0 Pro.
- **Three-Tier Pricing Matrix:** We’ve introduced a new **Pay-Per-Event** billing system. You now have the power to choose between **Basic**, **Standard**, and **Premium** tiers to match your project’s budget and quality needs.
- **Duration-Based Billing:** No more flat fees for short clips. Only need a 3-second hook? You pay less. Need a full 10-second cinematic ad? You only pay for the extra compute.
- **Enhanced I2V Logic:** Improved Image-to-Video (I2V) handling for Wan 2.2 and other models, ensuring better product consistency from your uploaded reference images.
- **Success-First Billing:** We’ve updated our core logic—the bulk of your credits are now only charged upon **successful** video generation. If the AI fails, you don't pay the tier or duration fees.

## Features

- Generate multiple **video ad variants** in a single run.
- Generate **high performing** ads for your social media compaigns.
- Customize **video format, resolution, and duration**.
- Supports **optional reference images** for visual guidance.
- Logs progress during video generation so users know to be patient.
- Pushes full metadata to Apify dataset for tracking and billing.

---

## What kind of data can be collected?

We do not collect any personal user data. All inputs, generated videos, and metadata belong to the user running the actor. Each user only has access to their own dataset.

---

## 💰 Why Choose This Actor? (Pay-for-Success)

Most AI video generators charge a high flat fee regardless of whether the AI "hallucinates" or fails to render. We believe you should only pay for cinematic value.

**Zero Risk Entry:** We charge a minimal "Handshake Fee" ($0.10) to initiate the GPU. If the API fails or times out, you aren't stuck with a full bill.

**Dynamic Tiers:** Using an advanced "Resource Ladder," our Actor calculates costs based on your specific settings. Want a quick 3-second preview? You pay significantly less than a full 10-second HD production.

**High-Fidelity Assurance:** The "Success Surcharge" only triggers when a valid video URL is generated and stored for you.
Stop paying for AI "errors" and start paying for results.

---

### 💰 Estimated Run Costs

Pricing is transparent and based on a **Base Tier Fee** (depending on the AI model selected) plus a **Duration Fee**. You are only charged the primary fees upon successful video generation.

| Tier | Model Examples | 3 Seconds | 5 Seconds |
| --- | --- | --- | --- |
| **Basic** | Wan 2.2, PixVerse, Hailuo 02 | **~$3.40** | **~$4.40** |
| **Standard** | Sora 2, Seedance 1.0, Veo Fast | **~$8.30** | **~$9.30** |
| **Premium** | Sora 2 Pro, Kling Master, Veo+Audio | **$13.30** | **~$14.30** |

### How it works:

**1. Orchestration Fee ($0.40):** Includes orchestration, start-up, tier-basic, and dataset storage fees.

**2. Base Tier Surcharge:**

- **Basic:** $0.10 (Already in ochestration fee)
- **Standard:** $5.00
- **Premium:** $10.00

**3. Duration Credits:**

- **3 Seconds:** $3.00
- **5 Seconds:** $4.00
- **10 Seconds:** $5.00

### Optional Quality Subcharges:

- **Low Resolution:** $0.50
- **High Resolution:** $1.00
- **High Quailty Config:** $1.00
- **Low Quality Config:** $0.50

**Example 1:** Generating a **5-second** video using **Sora 2 (Standard)** would cost:
$0.40 (Fee) + $5.00 (Standard Tier) + $4.00 (Duration) = $9.30 total.

**Example 2:** A 10-second cinematic ad using Kling Master (Premium) at Standard Resolution costs:
$0.40 (Fixed) + $10.00 (Premium Tier) + $5.00 (Duration) = $15.30 total.

> **Note:** These are estimates based on a successful run. You are only charged the bulk of the fee upon successful video generation. Optional settings like "High Quality" or "Extreme Resolution" may add a small surcharge of $0.50 - $1.00 to the totals above.

## Actor's Input

There are **required and optional inputs**.

### Required Inputs:

| Input | Type | Description |
| --- | --- | --- |
| `model` | string. | Name of the model. Example: `"Basic (Wan 2.2)"` |
| `productName` | string | Name of your product. Example: `"Organic Green Tea"` |
| `targetAudience` | array | Target audience. Example: `"Women 18-35, Fitness Enthusiasts"` |
| `platform` | string | Target platform for the ad. Options: `"instagram"`, `"tiktok"`, `"youtube"`, `"facebook"` |
| `videoFormat` | string | Video format. Options: `"auto"`, `"portrait"`, `"landscape_hd"`, `"landscape"`, `"square"`, `"low"` |
| `adDuration` | string | Duration of the ad in seconds. Options: `"3"`, `"5"`, `"10"` |
| `basePrompt` | string | Base prompt to guide AI video generation. Example: `"Create an engaging ad for our organic green tea..."` |

### Optional Inputs:

| Input | Type | Description |
| --- | --- | --- |
| `adGoal` | string | Goal of your ad. Example: `"Increase brand awareness"` |
| `referenceImages` | string | Upload 1-3 reference images of your product |
| `brandTone` | string | Tone of your brand. Example: `"Luxury"`, `"Fun"` |
| `brandStory` | string | Describe your brand story in 10–40 words. Example: `"Our brand started with a passion for organic tea..."` |
| `visualStyle` | string | Video style. Options: `"Cinematic"`, `"Animated"`, `"UGC"`, `"Artistic"`, `"Normal"` |
| `keySellingPoints` | string | Key product features, separated by commas. Example: `"No Sugar, Organic, Vegan"` |
| `colors` | array | Up to 3 hex colors to match brand identity. Example: `"#87CEFA\n#C2C2C2\n#000000"` |
| `variants` | string | Video variants mode. Options: `"none"`, `"similar"`, `"different"` |

---

## Actor's Output

The actor generates **video ad variants** and pushes them to the Apify dataset. Each dataset row contains the following fields:

| Field | Description |
| --- | --- |
| `model` | Name of the model used |
| `productName` | Name of the product |
| `referenceImages 1-3` | Upload Reference Images |
| `targetAudience` | List of target audience segments |
| `adGoal` | Goal of the ad |
| `platform` | Target platform |
| `videoFormat` | Selected video format |
| `width` / `height` | Resolution of the generated video |
| `adDurationSeconds` | Duration of the ad video in seconds |
| `brandTone` | Brand tone |
| `brandStory` | Brand story text |
| `visualStyle` | Selected visual style |
| `keySellingPoints` | Comma-separated key selling points |
| `colors` | Brand colors |
| `basePrompt` | Base prompt used for AI generation |
| `variantsMode` | Selected variant mode (`none`, `similar`, `different`) |
| `variant` | Variant index (1, 2, or 3) |
| `originalVideoUrl` | Together AI-hosted video URL |
| `apifyVideoUrl` | Apify KV-hosted video URL |
| `createdAt` | Timestamp of video creation |

---

### Example Inputs

```
{
    "adDuration": "3",
    "adGoal": "Promote comfort and performance for active lifestyles",
    "basePrompt": "Create a promotional video of a person hiking on a snowy mountain.",
    "brandStory": "Born in 1973 for the rugged New England elements, Timberland began with a single mission: to create a waterproof leather boot that worked as hard as the people wearing them. This \"Original Yellow Boot\" unexpectedly transitioned from construction sites to the heart of hip-hop culture, proving that authentic utility has no boundaries. Today, the brand blends that gritty heritage with a commitment to sustainability, crafting gear designed to protect both the wearer and the outdoors.",
    "platform": "tiktok",
    "productName": "Timberland Shoes",
    "referenceImage1": "https://api.apify.com/v2/key-value-stores/co4aFUG8fAqH7JC4k/records/Hf23650282f7747e392c1f07519ae03c5e.png",
    "targetAudience": "Hikers, Construction workers, Students"
}
```

## 🚀 Prompting Guide

**Better prompts lead to cinematic results.**

If you want to generate short video of your product from reference image, then it is good to provide only one clear reference image. Image should show your product clearly with **white background** and good **lighting**. Image urls must be publicly accessible and direct links to image files (e.g., ending in .jpg, .png). In base prompt, you can write "Use the reference image as the exact base frame. Do not change the person’s face, body, clothing, or product. Preserve identity, pose, background, and proportions. Do not hallucinate, etc." Please note that better prompting leads to better results.

For longer videos, use 3 high resolution reference images with different camera angles. You can write your brand story, Ad goal and other inputs. You can choose "similar" or "different" variants. For better results, try different inputs to check, which one gives you best results.

## 📸 Image Upload Guidelines

To ensure the best video quality and avoid "Invalid Frame" errors, please follow these requirements for your reference images

**1. Match Your Aspect Ratio**

The most common cause of failure is a mismatch between your Image Shape and your Target Platform.

For TikTok / Instagram Reels: Upload Vertical (9:16) images.

For YouTube / Cinematic: Upload Horizontal (16:9) images.

For Facebook / Feed Posts: Upload Square (1:1) images.

Tip: If you upload a Square image but select "Instagram (9:16)" as the platform, the generation may fail because the AI cannot "fill in" the missing top and bottom of the frame.

**2. Supported Formats & Size**

Formats: .jpg, .jpeg, .png, or .webp.

Max Size: Keep image files under 5MB for faster processing.

Resolution: Aim for at least 720px on the shortest side. Low-resolution "thumbnails" will result in blurry, pixelated videos.

**3. Subject Placement**

The AI uses the first image as the "anchor." Ensure your product is:

Centered: Keep the main subject in the middle of the frame.

Unobstructed: Avoid heavy text overlays or watermarks on the reference images, as the AI will try to "melt" or animate the text.

## Workflow automation

Integrate **AI Video Ads Generator** with any app and automate your workflow such as "Make" [[https://www.make.com/en](https://www.make.com/en)], "Zapier" [[https://zapier.com/](https://zapier.com/)], "n8n" [[https://n8n.io/](https://n8n.io/)], etc."

If you’re looking to weave this into a larger tech stack or automate your content pipeline, you can bypass the manual interface and interact with the **AI Video Ads Generator** via the Apify API.

## Developer Integration

You can get started quickly by installing the official client libraries for your preferred environment:

Node.js: Add the apify-client package via NPM.

Python: Grab the apify-client package from PyPI.

Check this API documentation: [[https://docs.apify.com/api/v2](https://docs.apify.com/api/v2)]

You can use it with other actors too. One actor that you can use it with is:

(This actor generates AI based audio voiceovers for your video Ads) [[https://apify.com/peaceful_pushpins/ai-video-to-voiceover-generator](https://apify.com/peaceful_pushpins/ai-video-to-voiceover-generator)]

## Retention policy

The retention policy of data for this actor is 31 days. However, there is also a video url generated by third-party service and they wrote that url link is valid for 7 days. However, links can be broken for several reasons before this. Therefore, this actor
also downloads and save video in Apify store. You can access that link through "apifyVideoUrl" output. Still it is best for you
you download a video on local device and export data.

## Error Handling & Support

The actor can fail due to many reasons because it rely on third party services. We tested it and always trying to improve it's performance. It is good to wait for actor to complete it's job. However, if you found any technical issue or bug you can create
an issue on the Actor's[Issues tab](https://console.apify.com/actors/P01NHGv0OxFAdl77y/issues).

## 💸 Payment Structure

This Actor uses a **Pay-Per-Event (PPE)** monetization model to give you maximum flexibility and control over your budget. Instead of a flat fee, you only pay for the specific AI "brain power" and video length you choose.

- **Entry-Level Pricing:** Standard 3-second generations using our Basic Tier models (like Wan 2.2) start as low as **$3.40**.
- **Professional Tiering:** Intermediate models (Sora 2, Kling Pro) offer a balance of quality and cost, while **Premium Tiers** (Sora 2 Pro, Google Veo 3.0) provide cinematic-grade results for high-stakes campaigns.
- **Maximum Efficiency:** Most high-definition, 10-second cinematic videos are capped around **$15.30**, offering a 50% saving compared to the industry average of $30.00.

## ✨ What's Next?

Currently, this Actor specializes in cinematic visual generation and does not support audio. We are hard at work on our next major update, which will introduce another actor that works with it. This update will also feature synchronized background music and AI-generated voiceovers to complete your marketing toolkit.

## License

This actor is provided as-is. The user who generates content using this tool owns the resulting video outputs. By using this actor, you agree to comply with the individual usage policies and terms of service of the underlying model providers (including but not limited to OpenAI, Google, Alibaba Wan, Kling, and MiniMax). You claim full rights over your generated content and you are fully accountable for your use of the models. You must not generate or share content that violates applicable laws, causes harm to individuals or groups, disseminates private personal information, spreads misinformation, or targets vulnerable populations.