<img width="1366" height="768" alt="Screenshot (411)" src="https://github.com/user-attachments/assets/e3a413d9-717d-4549-b611-2cde529a3cab" />



# 🚀 LinkedIn AI Post + Image Generator (n8n Workflow)

This repository contains my **n8n automation workflow** that generates:

✅ Educational and engaging LinkedIn posts  
✅ LinkedIn carousel/image prompts  
✅ AI-generated images using Google Gemini  
✅ Automated delivery to Gmail  

This project is part of my journey of learning and building automation systems in public.

---

## 📌 Project Overview

Creating LinkedIn content consistently can be stressful.

So I built a workflow in **n8n** that automates the entire process.

With just a topic and target audience, the workflow can generate:
- A complete LinkedIn post
- A carousel/image prompt
- A ready-to-use AI-generated image
- An email containing everything for easy posting

---

## 🎯 What This Workflow Does

This automation workflow takes input from a form and performs the following actions:

### ✅ Step 1: Collect User Input (Form Trigger)
The workflow starts with a form submission that collects:
- **Email**
- **Topic**
- **Target Audience**

---

### ✅ Step 2: Generate a LinkedIn Post (AI Agent)
The first AI Agent generates a professional LinkedIn post that includes:

- A strong hook (first 2 lines)
- Clear explanation and teaching section
- Bullet points for readability
- Key takeaways
- CTA (call-to-action)
- 5–10 relevant hashtags

---

### ✅ Step 3: Web Search Support (Tavily Tool)
The workflow includes **Tavily Search API** to support the AI Agent with online context.

This helps the content to be more relevant and up-to-date.

---

### ✅ Step 4: Convert the Post to an Image Prompt (AI Agent1)
The second AI Agent takes the LinkedIn post and converts it into:

- Image type recommendation (single post image or carousel)
- Design style suggestion
- Color palette (hex format)
- Slide breakdown (if carousel)
- Text content for slides
- Final AI prompt for image generation tools

---

### ✅ Step 5: Generate Image Using Gemini
The prompt generated from AI Agent1 is sent to the Google Gemini image generation model:

**models/gemini-2.5-flash-image**

This produces a visual output suitable for LinkedIn posting.

---

### ✅ Step 6: Send Final Output to Gmail
Finally, the workflow sends the generated results to Gmail including:
- The LinkedIn post
- The carousel/image prompt output

This makes it easy to copy and publish immediately.

---

## 🧠 Key Features

- Automated LinkedIn post writing
- Educational + engaging writing format
- Carousel prompt generation
- AI-powered image generation
- Email delivery system
- Built entirely with n8n

---

## 🛠 Tools & Technologies Used

- **n8n**
- **LangChain AI Agent Node**
- **OpenAI GPT-5-mini**
- **Tavily Search API**
- **Google Gemini Image Model**
- **Gmail Node**

---

## 🔄 Workflow Structure (Node Flow)

The workflow follows this structure:

1. **Form Trigger**
2. **AI Agent (LinkedIn Post Generator)**
3. **AI Agent1 (Image Prompt Generator)**
4. **Google Gemini (Generate Image)**
5. **Gmail (Send Output)**

---

## 📥 How to Use This Workflow

### Step 1: Import Workflow into n8n
1. Open your n8n dashboard
2. Click **Workflows**
3. Select **Import from File** or **Paste JSON**
4. Paste the workflow JSON and save

---

### Step 2: Configure Credentials
Make sure you have the following credentials configured:

- OpenAI API Key (or n8n OpenAI credits)
- Tavily API Key
- Google Gemini API Key
- Gmail OAuth2 credentials

---

### Step 3: Run the Workflow
Submit the form with:
- Your email
- Topic
- Target audience

Then check your email inbox for the generated post and image prompt.

---

## 🧪 Example Input

```json
{
  "Email": "example@gmail.com",
  "topic": "How to automate LinkedIn posting with n8n",
  "target audience": "DevOps engineers"
}
