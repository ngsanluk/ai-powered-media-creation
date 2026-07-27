# AI Powered Multimedia Creation

![](./images/banner.jpg)

This tutorial introduces a comprehensive approach to creating multimedia content using AI technologies. It covers various tools and techniques for generating images, videos, and audio, as well as integrating them into cohesive projects.

# Hello! My name is Sunny 🌞

![](./images/sunny-ng.png)

[Sunny Ng](https://training.imagenation.com.hk/#sunny-ng)  
**Founder / Master Trainer** at [Image Nation](https://training.imagenation.com.hk)  
**Part-time Lecturer** at HKU, HKUSPACE, Education University of Hong Kong  
**Email**: sunny.ng@imagenation.com.hk or sunnyng@eduhk.hk  
**Website**: [https://training.imagenation.com.hk](https://training.imagenation.com.hk)

# Useful Keyboard Shortcuts

| Keyboard Shortcut | Description                                         |
| ----------------- | --------------------------------------------------- |
| `SHIFT` + `ENTER` | Move cursor to next line without sending out prompt |
| `CTRL` + Click    | Open a link in a NEW browser tab                    |
| `CTRL` + `Z`      | Undo last action                                    |
| `CTRL` + `C`      | Copy selected text                                  |
| `CTRL` + `V`      | Paste copied text                                   |
| `WIN` + `D`       | Show Windows Desktop                                |
| `CTRL` + `F`      | Search on the current page                          |

# Popular GenAI Tools

It is more effective to keep multiple browser tabs open for different tools at the same time.

To open the following AI tools in a **NEW** browser tab, hold `CTRL` (`CMD` on Mac) when clicking the links below.

- [Gemini](https://gemini.google.com) - Google Gemini is a powerful, multimodal large language model developed by Google that can understand and process a wide range of information, including text, images, canvas (apps),audio, and video.
- [Perplexity](https://www.perplexity.ai) - AI search engine that provides concise answers with sources.
- [Microsoft Copilot](https://copilot.microsoft.com/) - Free Microsoft AI assisant.
- [Microsoft 365 Copilot](https://m365.cloud.microsoft/) - AI assistant integrated into Microsoft 365 apps.
- [Grok](https://grok.com) - AI tool for generating text and code.
- [Poe](https://poe.com) - Platform to access multiple AI models in one place.
- [Qwen](https://chat.qwen.ai) - Conversational AI for various tasks
- [Doubao](https://www.doubao.com) - Conversational AI for various tasks
- [DeepSeek](https://www.deepseek.com) - Conversational AI for various tasks (**NOT** a multi-modal tool)

- [LMArena](https://lmarena.ai) - Compare and explore different large language models.
- [Notion AI](https://www.notion.com) - Note-taking and productivity app with AI features.

# Design Tools

- [Canva](https://www.canva.com) - Graphic design platform with AI-powered tools. Great for PowerPoint Generation.
- [Napkin AI](https://www.napkin.ai/) - The visual AI for business storytelling.
- [newarc](https://www.newarc.ai/) - AI-powered fashion creative platform.

# Image Generation/Editing Tools

- [VisualGPT](https://visualgpt.io) - Photo Editor with AI / Image Generation
- [Yeri AI](https://yeri.ai/) - Open-source image generation model. Previously know as Stablediffusion.
- [ideogram](https://ideogram.ai/) - AI-powered image generation platform.

# Speech Synthesis / Audio Editing Tools

- [narakeet](https://www.narakeet.com/languages/chinese-text-to-speech/) - Easily Create Voiceovers Using Realistic Text to Speech
- [ElevenLabs](https://elevenlabs.io) - AI-powered text-to-speech platform.
- [Cleanvoice AI](https://cleanvoice.ai) - Audio editing tool that removes filler words, stutters, and long pauses from audio recordings.

# Video Generation Tools

- [Kling AI](https://app.klingai.com) - AI-powered video creation platform.
- [Hailuo AI](https://hailuoai.video) - AI-powered video creation platform.
- [Runway](https://runwayml.com) - AI-powered video editing and creation

# 3D Tools

- [Tripoai](https://studio.tripo3d.ai) - AI-powered 3D content creation platform.

# Other Tech Tools for Teaching & Learning

- [Google Sites](https://sites.google.com/) - Free website builder by Google, great for creating a class website or portfolio.
- [DILLINGER](https://dillinger.io/) - Online Markdown playground/editor.

# Mastering RICE FACT Effective Prompting

RICE FACT is a useful framework to help you structure your prompts effectively when using AI tools. It stands for Role, Instruction, Context, Example, Format, Action, Constraint, and Tone. By incorporating these components into your prompts, you can guide the AI to generate more accurate and relevant responses.

There are other prompting frameworks such as **ICIO** (Instruction, Context, Input, Output), **SCQA** (Situation, Complication, Question, Answer) and **STAR** (Situation, Task, Action, Result), they all have their own advantages and disadvantages. RICE FACT is more comprehensive and flexible, allowing you to include various elements in your prompts to achieve better results.

**Beginner Pitfall**: AI beginner users tend to use simple **Instruction-only** prompts, which often lead to vague and irrelevant responses. By adding more prompt components such as Role, Context, Example, Format, Action, Constraint, and Tone, you can significantly improve the quality of the AI's responses.

![RICE FACT](./images/rice-fact.png)

**Tips 1**: You can just click the copy button to replicate the prompt in your AI ssistant. It's OKAY to include the RICE FACT tags in your prompt.  
**Tips 2**: In your future prompting, You DON'T actually have to specifically add these tags in your prompts. They are just there to help you better understand the prompt structure.  
**Tips 3**: It's NOT common to include all RICE FACT components in a single prompt.  
**Tips 4**: In some articles, A is referred as Action while some other articles refer to it as Audience. You can choose either one depending on the context of your prompt.

**Instrustion** only

```
Role        →
Instruction → Explain what GenAI is.
Context     →
Example     →
Format      →
Action      →
Constraint  →
Tone        →
```

---

**Instruction** + **Format**

```
Role        →
Instruction → Explain what GenAI is.
Context     →
Example     →
Format      → Use one sentence.
Action      →
Constraint  →
Constraint  →
```

---

**Role** + **Instruction** + **Format**

```

Role        → You are a secondary teacher.
Instruction → Explain what GenAI is.
Context     →
Example     →
Format      → Use one sentence.
Action      →
Constraint  →
Tone        →

```

---

**Role** + **Instruction** + **Format**

```

Role        → You are a kindergarten teacher.
Instruction → Explain what GenAI is.
Context     →
Example     →
Format      → Use one sentence.
Action      →
Constraint  →
Tone        →

```

---

**Role** + **Instruction** + **Context**

```

Role        → You are a tech trainer.
Instruction → Explain what GenAI is.
Context     → The target audience are non-technical executives.
Example     →
Format      →
Action      →
Constraint  →
Tone        →

```

---

**Instruction** + **Format**

```
Role        →
Instruction → Explain what GenAI is.
Context     →
Example     →
Format      → Use three bullet points.
Action      →
Constraint  →
Tone        →
```

---

**Instruction** + **Format** + **Constraint**

```
Role        →
Instruction → Explain what GenAI is.
Context     →
Example     →
Format      → Use three bullet points.
Action      →
Constraint  → Each bullet points not more than 15 words.
Tone        →
```

---

**Instruction** + **Example**

```
Role        →
Instruction → Generate 10 dummy customer records as below
Context     →
Example     → CustID, CustName, Email, Mobile, Address
Format      →
Action      →
Constraint  →
Tone        →
```

---

# Managing Prompts and AI Responses

To effectively manage your prompts and the AI's responses, it's important to keep a record of your interactions. This can help you track the effectiveness of different prompts and refine your approach over time. You can use tools like **Notion** (or **Microsoft Loop**) to document the AI's responses, and any notes on what worked well or what could be improved. This practice will enable you to build a library of effective prompts that you can refer back to in the future.

![](https://images.ctfassets.net/spoqsaf9291f/qXV2CxPM49YD1CyctsYqN/8641db8bc7cbf7799a5f9665f94708f0/update_template_home.png)

Notion is a great tool for this purpose because it allows you to organize your prompts and responses in a structured way, making it easy to review and analyze your interactions with the AI.

It supports rich **block types**, such as text, headings, bullet points, tables, and more, which can help you format your notes effectively. You can also use Notion's database features to create a searchable library of prompts and responses, making it easier to find specific interactions when needed.

![](https://images.ctfassets.net/spoqsaf9291f/63ECPZnP3YOcia7Jcc5Rnf/072c2e871e851151f25b9e5201a24623/whatisablock1.png)

## Let's Practice Notion

- Addding New Page
- Giving Page Title
- Add a banner image to theme a page
- Add icon to make the page more recognizable
- Adding images
- Adding embedded videos
- Adding Google Map
- Cross-devices features

# Mastering Image Generation with AI

Popular Image Generation Tools

- [Gemini](https://gemini.google.com) - Google Gemini is a powerful, multimodal large language model developed by Google that can understand and process a wide range of information, including text, images, canvas (apps),audio, and video.
- [VisualGPT](https://visualgpt.io) - Photo Editor with AI / Image Generation
- [Yeri AI](https://yeri.ai/) - Open-source image generation model. Previously know as Stablediffusion.

## Using Gemini Nano Banana

![](https://lh3.googleusercontent.com/V9C9TW7eB9C-7qgcvO2DPfHNDCL5OSBET7yAAeilWBphYOddyGpNZY7Hxpb0WLgJyp2mcrPMkcU3WZaKpcMYeiHUSk9rAI7RFTg=e365-pa-nu-s0)

When you instruct Gemini to generate images, Nano Banana will be activated to create images based on your prompts. You can specify the style, content, and other parameters to get the desired images for your teaching materials or presentations.

## Text to Image

You can simply describe the image you want to generate in your prompt, and Gemini will create an image based on your description. For example, you can ask Gemini to generate an image of a `sunny beach with palm trees and clear blue water` or `a futuristic city skyline at night`. The more detailed your description, the better the generated image will match your expectations.

---

```
generate a chinese ink painting of ancient chinese city. show busy market full of shops and people.
```

![](./images/chinese-city-ink.png)

---

```
generate a chinese ink paiting of ancient chinese city next to a river. show busy market full of shops and people.
```

![](./images/chinese-city-next-to-river.png)

---

# Image Generation Prompting Ingredients

To write effective prompts for images generation, consider the following elements:

- Subject
- Background/Scene
- Adjective
- Style
- Lighting

---

**Bad Prompt**:

```
Generate a picture of a cat
```

You might be expecting a white cat, yet AI gives you black cat. Why? Because the prompt is too vague. You need to provide more details to guide the AI in generating the desired image.

---

**Good Prompt**:

```
Subject 	→ Generate a picture of a cat
Background 	→ sitting on a sofa. Behind is a window with curtain.
Adjective 	→ The cat is white.
Style 		→ Make the style realistic.
Lighting	→ Use dramatic lighting.
```

![](./images/cat-good-prompt.jpg)

---

## Image-to-Image Editing

You can feed image and ask Gemini to edit the image(s) based on your instructions. For example, you can ask Gemini to change the background of an image, add or remove certain elements, or apply specific filters to enhance the visual appeal of the image.

```
Turn this photo into a character figure.
Behind it, place a figure box with the character image printed on it,
and a computer showing the Blender modeling process on its screen.
In front of the box, add a round plastic base with the figure placed on it.
Use the figure's vinyl material.
Set the scene in home studio
```

![](./images/bruce-lee.jpeg)

![](./images/gemini-bruce-lee-figure.png)

## Image as Style Reference

You can also feed image as style reference and instruct Gemini to use it as target style to edit your own image in the same style.

## Reverse Engineering

In Visual GPT, you can use the "Reverse Engineering" feature to analyze an image and understand how it was created. This can help you learn about different styles and techniques used in image generation, allowing you to replicate or modify them in your own projects.

# Visual Designs Generation

**Tools**

- [Canva](https://www.canva.com) - Graphic design platform with AI-powered tools.
- [Napkin AI](https://www.napkin.ai/) - Turn texts into visual designs.
- [newarc](https://www.newarc.ai/) - AI-powered fashion creative platform.

## Getting Familiar with Canva User Interface

![](https://content-management-files.canva.com/3fabe0c0-4a3c-4e31-b37c-53b68047b7e4/UI-Design_how-to2x.png?resize-format=auto&resize-quality=70)

Canva's user interface is intuitive and user-friendly. Here are some key components to get you started:

**Main Navigation Bar**: Located at the top of the screen, this bar provides access to various features such as templates, elements, text, and uploads.

![](./images/canva-main-nav.png)

**Design Tool Bar**: When you are working on a design, this toolbar appears on the top of the canvas, offering options to customize your design elements, including color, font, size, and alignment.

![](./images/canva-design-tool-bar.png)

## Creating Social Media Graphics (Instagram, Facebook, LinkedIn)

Focus: Contrast, modern aesthetics, and platform-appropriate typography.

**Instagram Post for a Minimalist Skincare Brand**

```
A portrait Instagram post for a sustainable skincare brand. Use a minimalist design style with an earthy tone color palette (sage green, beige, and warm white). Features clean layout, ample white space, and a serif font for the main title to evoke a premium, calm feel.
```

Use the prompt above in Canva AI, you will be able to generate designs similar to below.

![](./images/example-1.1.png)

---

## Creating Marketing & Promotional Material (Flyers, Posters, Business Cards)

Focus: Visual hierarchy, mood creation, and branding basics.

**Flyer for a Local Farmers Market**

```
An A4 flyer for a community weekend farmers market. Style: Rustic and organic. Use a color palette of olive green, warm gold, and textured brown. Use a friendly, slightly rounded slab-serif font for the headers to give a welcoming, handcrafted feel.
```

Use the prompt above in Canva AI, you will be able to generate designs similar to below.

![](./images/example-2.1.png)

---

## Creating Professional & Business Documents (Presentations, Proposals, Resumes)

Focus: Data readability, structure, and clean presentation formatting.

**Pitch Deck Presentation for a Clean-Energy Startup**

```
A 5-slide presentation deck for a renewable energy startup. Style: Clean and corporate. Use a trustworthy color scheme of deep navy blue, bright mint green, and clean white. Feature high-readability with a prominent humanist sans-serif font (like Open Sans or Calibri style) for clear data delivery.
```

For presentation generation, you would have to prepare the content and structure of the slides, then use Canva AI to generate the visual design based on the prompt above.

![](./images/example-3.1.png)

---

## Creating Digital Content & Web Assets (YouTube, Web Banners, Infographics)

Focus: High-impact visibility, eye-catching focal points, and storytelling layout.

**YouTube Thumbnail for a Travel Vlogger**

```
An eye-catching YouTube thumbnail about traveling in Japan. Style: Vibrant and high-energy. Use an ultra-bright color scheme featuring neon pink and deep purple gradients. Use an extra-bold, shadowed display font for the text overlay to ensure it is readable at small sizes.
```

Use the prompt above in Canva AI, you will be able to generate designs similar to below.

![](./images/example-4.1.png)

---

## Exporting

Reach out to the **Share** button at the top right corner of the Canva interface. From there, you can choose to download your design in various formats such as PNG, JPG, PDF, or even directly share it to social media platforms.

![](./images/canva-export.png)

# Photo / Video / Icon Stock Libraries

Images/Video generation tools are slow and expensive. Sometimes, it is more efficient to use free stock photo/video/icon libraries.

- [Unsplash](https://unsplash.com) - Free high-quality photos.
- [Pexels](https://www.pexels.com) - Free stock photos and videos.
- [Magnific](https://www.magnific.com/app) - Free vectors, stock photos, PSD, and icons.
- [Icons8](https://icons8.com) - Free icons and images.
- [Flaticon](https://www.flaticon.com) - Free icons in various formats.
