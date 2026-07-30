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

## Photo / Video / Icon Stock Libraries

Images/Video generation tools are slow and expensive. Sometimes, it is more efficient to use free stock photo/video/icon libraries.

- [Unsplash](https://unsplash.com) - Free high-quality photos.
- [Pexels](https://www.pexels.com) - Free stock photos and videos.
- [Magnific](https://www.magnific.com/app) - Free vectors, stock photos, PSD, and icons.
- [Icons8](https://icons8.com) - Free icons and images.
- [Flaticon](https://www.flaticon.com) - Free icons in various formats.

# Speech Synthesing / Audio Editing

![](https://www.narakeet.com/assets/howto/20230403-tts-announcements-poster-x304.png)

Speech synthesis, also known as text-to-speech (TTS), is a technology that converts written text into spoken words. With AI-powered TTS tools, you can create natural-sounding audio from your text content, which can be useful for creating audio materials for audio podcasts, voiceovers, and accessibility features.

**Tools**:

- [narakeet](https://www.narakeet.com/languages/chinese-text-to-speech/) - Easily Create Voiceovers Using Realistic Text to Speech
- [ElevenLabs](https://elevenlabs.io) - AI-powered text-to-speech platform.
- [Cleanvoice AI](https://cleanvoice.ai) - Audio editing tool that removes filler words, stutters, and long pauses from audio recordings.

For spoken Cantonese, you can use AI tools to convert written-form texts to spoken Cantonese form using the following prompt.

```
Covert the following written Chinese to Cantonese spoken script
PASTE YOUR ORIGINAL TEXTS HERE
```

**Understand SSML (Speech Synthesis Markup Language)**
SSML is an XML-based markup language that allows you to control the pronunciation, volume, and other aspects of text-to-speech output.

![](https://developers.google.com/static/assistant/actions/images/ssml-simulator.png)

# Music Generation

![](https://lh3.googleusercontent.com/Yug82SxMB_Lkoh1cW_QSmupaA8IYlKVM4stIDTyH05eSbeW5fNg00LFWCbxkBaCmBHg2jkGg8wJ5MF0CE0m8P3Mntkf0gLnhvsay)

Music generation is the process of creating original music tracks using AI algorithms. These tools can analyze existing music patterns and generate new compositions based on user-defined parameters such as genre, mood, tempo, and instrumentation. This technology can be used for creating background music for videos, games, or personal projects.

**Tools**:

- [Soundraw](https://soundraw.io/generate_music) - AI music generator that allows you to create original music tracks based on your preferences and needs.
  ![](<https://cdn.prod.website-files.com/66220cdf3ea5b4c14cea0697/6646be55178b9d165b26eb78_TOP_en%20(4).png>)
- [Suno AI](https://suno.ai/) - AI music generator that allows you to create original music tracks based on your preferences and needs.
  ![](https://cdn-o.suno.com/studio-landing-page-stems.webp)
- [MusicGPT](https://musicgpt.com/) - AI music generator that allows you to create original music tracks based on your preferences and needs.
  ![](https://imagedelivery.net/IEMzXmjRvW0g933AN5ejrA/assetsbulletsitefiles-302fb3f1-e8fa-800e-8cb7-d120107e715c-attachmente218ba1b-abe9-4e4a-9d2a-8f4a120d5a3aframe_1618874129jpg/public)
- [Gemini](https://gemini.google.com) - Google Gemini is a powerful, multimodal large language model developed by Google that can understand and process a wide range of information, including text, images, canvas (apps),audio, and video.
  ![](https://lh3.googleusercontent.com/yCDxqJISeebCFYXnWGjPDymB_Cxsbtchhl-euH2F3dPP30K8F2WKbsgq3Ggh_p4t3PmlNJEZ-ZwxC1ZFy9y4o5W-Bed6-8cxeZEW=e365-pa-nu-s0)
- [Doubao](https://www.doubao.com) - Conversational AI for various tasks

## Music Generation Prompting Ingredients

When creating a prompt for music generation, consider including the following elements:

1. **Genre**: Specify the musical genre (e.g., jazz, classical, electronic).
2. **Mood**: Define the emotional tone (e.g., happy, melancholic, energetic).
3. **Tempo**: Indicate the speed of the music (e.g., slow, medium, fast).
4. **Instruments**: List the instruments you want to include (e.g., piano, guitar, drums).
5. **Style**: Describe the overall style or feel you're aiming for.

## Sample Music Generation Prompts

```
A relaxed 90s-style lo-fi hip-hop beat. Features a dusty, crackling vinyl effect, a smooth and jazzy electric piano chord progression, and a laid-back, mellow drum groove. Perfect for studying or relaxing. Tempo: 75 BPM. Mood: nostalgic, cozy, and calm.
```

---

```
A high-energy, modern synth-pop track with a driving electronic bassline, bright 80s-style synthesizers, and an upbeat, danceable four-on-the-floor drum rhythm. Upbeat, celebratory, and infectious energy. Tempo: 120 BPM. Mood: euphoric, confident, and fun.
```

---

```
A sweeping, cinematic orchestral track for a sci-fi film. Starts with a quiet, mysterious ambient synth and slow strings, then builds up to a powerful, epic climax with heavy brass, driving percussion, and a sense of awe. Tempo: slow to fast build-up. Mood: wondrous, heroic, and grand.
```

---

```
A dark, futuristic synthwave track with a heavy, pulsating bassline, fast-paced retro drum machines, and neon-vibe lead synths. Reminiscent of a high-speed car chase through a rain-slicked cyberpunk city at night. Tempo: 110 BPM. Mood: gritty, intense, and driving.
```

---

```
一首用于科幻电影的、气势磅礴的交响乐曲。以安静、神秘的氛围合成器和舒缓的弦乐拉开序幕，随后逐渐增强，加入厚重的铜管乐、激昂的打击乐，最终推向一个充满震撼与敬畏感的史诗级高潮。节奏：由慢至快的渐强。情绪：惊叹、英雄主义、宏大。
```

# Video Generation

Video generation is an exciting area of AI that allows users to create videos from text prompts or by feeding in still images. With AI video generation tools, students can bring their stories to life, create engaging content, and explore new ways of storytelling.

![](https://cdn.seedance2.ai/examples/seedance2/poster/2-poster.webp)

With AI video generation tools, creators can unleash their creativity and bring their ideas to life through videos. Without AI, a video shooting scene may take a team hours or days to set up, but with AI, it can be done in minutes.

You can also try Gemini, Yeri and Qwen. They provide some free credits for users to try out the video generation features. The resolution will be low and the length is short, but it's a good start for creators to explore the possibilities of AI video generation.

**Tools**:

- [Gemini](https://gemini.google.com) - Google Gemini is a powerful, multimodal large language model developed by Google that can understand and process a wide range of information, including text, images, canvas (apps),audio, and video.
- [Yeri AI](https://yeri.ai/) - Open-source image generation model. Previously know as Stablediffusion.
- [Qwen](https://chat.qwen.ai) - Conversational AI for various tasks.
- [Kling AI](https://app.klingai.com) - AI-powered video creation platform.
- [Hailuo AI](https://hailuoai.video) - AI-powered video creation platform.
- [Runway](https://runwayml.com) - AI-powered video editing and creation

## Video Generation Prompting Ingredients

When creating a prompt for video generation, consider including the following elements:

1. **Scene Description**: A clear description of the scene you want to generate.
2. **Characters**: Any characters that should be included in the video.
3. **Action**: The actions that the characters should perform.
4. **Setting**: The location or environment where the video takes place.
5. **Mood/Style**: The overall mood or style you want to convey (e.g., realistic, cartoonish, dramatic).

## A Simple Video Generation Prompt

```
A futuristic cityscape at night with flying cars and neon lights. The scene is set in a cyberpunk world with a dark, moody atmosphere.
```

![](./images/video-gen-example-1.jpeg)

## Embracing Camera Language

To create effective AI-generated videos, treat your prompt like a director’s instruction. A high-quality prompt typically follows this structure: **[Camera Movement/Angle]** + **[Subject Description]** + **[Environment/Setting]** + **[Lighting/Mood]** + **[Style/Technical Details]**.

**Specify the "Lens"**: You can add terms like "wide-angle lens" for landscapes or "shallow depth of field" (bokeh) to make your subject pop from the background.

**Define the Light**: Lighting dictates the mood. Use descriptors like "soft diffused light," "dramatic chiaroscuro," "golden hour," or "neon-lit" to control the atmosphere.

**Keep it Simple**: AI performs best when you provide one clear action or movement per prompt. If you need a long sequence, generate it in short, 5-to-10-second clips.

**Order Matters**: Place your most important camera instruction (like "Slow dolly in") at the very beginning of your prompt, as AI models weigh the first few words most heavily.

### Sample Prompts with Camera Movements/Angles

```
Slow dolly in on an elderly watchmaker sitting at a cluttered workbench, examining a tiny gear through a jeweler's loupe, warm candlelight, dust motes dancing in the air, hyper-realistic cinematic style
```

![](./images/video-gen-example-2.jpeg)

---

```
Tracking shot moving parallel to a futuristic motorcycle speeding through a rain-slicked cyberpunk street at night, neon reflections on the ground, high-speed motion blur, cinematic sci-fi aesthetic.
```

![](./images/video-gen-example-3.jpeg)

---

```
Crane up from a close-up of a single vibrant red rose in a garden to reveal an expansive, lush Victorian estate, soft morning mist, elegant and peaceful atmosphere, cinematic documentary style.
```

![](./images/video-gen-example-4.jpeg)

---

```
Low-angle orbit around a triumphant mountain climber standing on a snowy peak, camera circling slowly to reveal the vast, jagged mountain range behind them, golden hour, epic scale, photorealistic.
```

![](./images/video-gen-example-5.jpeg)

---

```
Handheld documentary-style footage, slightly shaky, following a street musician playing a cello in a bustling subway station, natural harsh fluorescent lighting, gritty urban texture, raw and authentic mood.
```

![](./images/video-gen-example-6.jpeg)

---

```
Top-down 'God's eye' view of a professional chef expertly plating a colorful gourmet meal on a minimalist white ceramic plate, clean studio lighting, high-end commercial food photography style.
```

![](./images/video-gen-example-7.jpeg)

---

```
Fast FPV drone dive starting from the top of a skyscraper, plummeting rapidly toward the busy city traffic below, weaving between buildings, vertigo-inducing, high-energy, crisp motion.
```

![](./images/video-gen-example-8.jpeg)

---

```
Close-up, rack focus: start with a sharp focus on a dewdrop on a blade of grass in the foreground, then shift focus to a blurry dragonfly hovering in the background, soft morning sunlight, macro photography style.
```

![](./images/video-gen-example-9.jpeg)

---

```
Slow, steady panoramic pan from left to right across a serene, crystal-clear turquoise beach at sunset, gentle waves lapping the shore, serene and calming vibe, high-definition travel vlog style.
```

![](./images/video-gen-example-10.jpeg)

---

## Image-to-Video Generation

![](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/PhototoVideo_SS.width-1300.png)

You can feed an image and ask the AI to generate a video based on that image. For example, you can provide an image of a landscape and ask the AI to create a video that shows the landscape changing over time, such as transitioning from day to night or showing different weather conditions.

# Understanding Vibe Coding

![](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/Vibecoding_Hero.width-1300.png)

Vibe coding is a new way of coding that uses AI to generate codes based on natural language prompts. With vibe coding, creators can write code in a more intuitive and creative way, without having to worry about programming syntax or technical details.

Here are some professional vibe coding tools on the market

- [Canva AI](https://www.canva.com/ai)
- [Wix](https://www.wix.com/)
- [Gemini](https://gemini.google.com)
- [Google Sites](https://sites.google.com/) - Free website builder by Google, great for creating a class website or portfolio.
- [Lovable](https://www.lovable.ai)
- [Github Copilot](https://github.com/features/copilot)

# Building Portfolio Website

![](https://content-management-files.canva.com/d418dfbb-1ae9-4066-ad85-8f6b4fd718e8/websites_ogimage_2x.png)

A portfolio website is a personal website that showcases your work, skills, and achievements. It serves as an online resume and a platform to present your projects, whether they are related to art, design, writing, programming, or any other field. A well-designed portfolio website can help you stand out to potential employers, clients, or collaborators.

**A Sample Prompts for Portfolio Website Generation**

```
Create an extremely minimalist, high-end gallery vibe, similar to a contemporary art museum’s website. The vibe is quiet, sophisticated, and focused entirely on the work. Use an abundance of negative space (white or a very soft, warm beige). Typography should be very delicate and classic, perhaps a modern serif. Images and videos should be sparse but massive. The project layout should not be a dense grid; instead, it should be a single, slow-scrolling column where each project gets its own full screen, focusing on one beautiful dummy photos from https://picsum.photos/ at a time. It should feel calm, curated, and premium.
```

![](./images/portfolio-website-sample.jpeg)
