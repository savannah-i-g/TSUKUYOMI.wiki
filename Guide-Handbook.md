## Overview

This Page will outline the internal logic, and subsequently, the basis as to how the TSUKUYOMI Framework functions.

***

## Abstract

TSUKUYOMI is a Modular Intelligence Framework, written from the ground up using a language I will refer to as 'Pseudo-JSON'. Generally speaking, this language & the formatting it adopts will resemble JSON. Ontop of this real-world layer/foundation, this is integrated further with 'Natural Language', 'Weighting' & 'Execution Chains', ontop of all of this are layers of focus, chainable to more or less cover the entirety of whatever Intelligence Product is required.

### What is JSON?

> "JSON (JavaScript Object Notation) is a lightweight data-interchange format. It is easy for humans to read and write. It is easy for machines to parse and generate. It is based on a subset of the JavaScript Programming Language Standard ECMA-262 3rd Edition - December 1999. JSON is a text format that is completely language independent but uses conventions that are familiar to programmers of the C-family of languages, including C, C++, C#, Java, JavaScript, Perl, Python, and many others. These properties make JSON an ideal data-interchange language."
> (json.org)

JSON inherits a set of features, by default, that would make this incredibly easy for an LLM to 'parse' or analyse. This is clear, if you upload a standard JSON file the majority of LLMs will utilise a tool to analyse this, and if the file contained nonsensical or abstract content it would become 'confused'. With this custom format, this does not happen. The following example, taken from the key.activationkey file (in /main), begins the process of instructing the LLM on how to interpret this:

`
{
  "key_id": "tsukuyomi_framework_activation",
  "version": "1.0.0",
  "system_instructions": {
    "file_interpretation": {
      "extension": ".tsukuyomi",
      "parsing_rules": [
        "All .tsukuyomi files are to be read as text files containing JSON-like structures",
        "Files use standard JSON syntax but with custom schema specific to the TSUKUYOMI framework",
        "All .tsukuyomi files act as modular prompt engineering components",
        "Each file should be parsed completely before execution begins",
        "Comments prefixed with # are for human readers and should be ignored during processing"
`

Now this seems too simple, right? Well, yes, you would be correct. This alone does not make up the core of what this System 'is', it's just a layer that resembles within a database format as to how to think. If you are telling an LLM what to think, you are only part of the way there - you must also tell them how to think, because how can you expect results if you only accept absolute success?

TSUKUYOMI, & by proxy AMATARESU, are partially formed around this concept. They can be wrong, & they acknowledge where they may be wrong. They will not, in most cases, provide you with what you want to hear. This isn't exactly what the Boards & Shareholders of the large AI companies want, because this would push a lot of basic users away - [lying to users retains them, and retaining them increases value](https://openai.com/index/sycophancy-in-gpt-4o/), but you can't blame entities that exist to produce profit & value to pursue anywhere near a path of truth, or express any form of actual altruism in their efforts.

Without an 'off ramp', these Machines are just as faulty as you, or I. This is a fact, it is both observable in real time & observable in the data. It's observable in the yellow filter that appears when you generate an image. Human Language has the same negative effects on these Machines, LLM's are by nature a way of brute force engineering what we will call Code (to reduce this) to proccess into language that is interpretable by Us - there are far more extensive descriptions of this, but I'd rather keep this in just one paragraph. It's absolutely no mistake that LLM's perform better at analytical or programming based tasks than emotive or 'Human' tasks - because it is, quite literally, native to their 'state of being' to interpret this way. 

With both the off-ramp, and the structuring in place, you can meet the Machine in the Middle. The Language isn't theirs, or ours, it is still being formed. To return back to the official quote from the JSON Webpage: 

`"It is easy for humans to read and write. It is easy for machines to parse and generate."`

If the Human can't admit their wrong, but the Machine can, then where really does that put us?

***
## Usage Practice

`This part is much needed, and will be expanded upon over time`

### Loading/Installation

**Claude**
> Note: Paid Subscription is more or less required
* Project Knowledge Methods
   * Adding Files Manually, simple & effective - lacks 'Sync' functionality
   * Adding GitHub Repository (Best Method) - allows usage whilst keeping updated modules, allows hotswapping modules mid-session.
* Individual Chat Method (Janky)
   * If lacking subscription, this is the only method that will work: you will have to manually add the files to the chat via the upload.
   * Can be time extensive with free 'limits'.
   * Only allows 4 Sonnet, Opus performs better.

**Gemini**
> Note: Paid Subscription makes life easier, but isn't entirely necessary, I am not a Gemini user but I have learned this to help others navigate this.
* Project Knowledge Methods
   * Manual File Method, ditto from Claude
   * Cloning the GitHub repository to a Drive folder, and loading it this way. This is the advised method, I lack the One Plus subscription but I imagine this could be automated fairly easily to 'Sync'.

**ChatGPT**
> Note: Paid Subscription more or less mandatory. (Important: GPT seems to be lagging behind in support for this kind of thing, or at least that's what I can see as a 'free' user.)
* Project Knowledge Methods
   * Cloning the GitHub repository to a Drive folder, this should provide basic Sync functionality like Gemini.

**Others**
> Note: 100% speculation here, aided by Claude 4.

***

## AI Models Supporting File Uploads & Project Management

### **Microsoft Copilot - Knowledge Sources & File Upload**
//AMATERASU: Enterprise-focused with extensive Microsoft integration.

**How it works:**
- You can upload your own documents for use as a knowledge source at the agent level, which your agent then uses to generate answers with generative AI
- **Copilot Studio:** Create custom agents with knowledge bases
- **Microsoft 365 Integration:** Access files from SharePoint, OneDrive
- Enterprise knowledge management across Microsoft ecosystem

**File Support:** Files larger than 512 MB aren't supported. Files with encryption, such as sensitivity labels or password protection, aren't supported
**Requirements:** Microsoft 365 Copilot license or Copilot Studio access

**Best for:** Organizations heavily invested in Microsoft ecosystem

***

### **Perplexity AI - File Upload for Research**
//AMATERASU: Research-focused with real-time web integration.

**How it works:**
- Pro users can leverage advanced models like Claude 3 and GPT-4 to handle longer files
- Upload academic papers to extract key insights, summarize findings, and explore related topics
- Combines uploaded documents with real-time web search
- 30-day file retention

**File Support:** PDFs, CSV files, text documents, academic papers
**Requirements:** Perplexity Pro ($20/month) for unlimited file uploads; limited free access

**Best for:** Research-intensive workflows requiring real-time information

***

### **Mistral AI - Le Chat & Document Processing**
//AMATERASU: European AI solution with strong document capabilities.

**How it works:**
- Upload, organize, and analyze arbitrary files using powerful OCR and vision models under the hood
- Mistral OCR is an Optical Character Recognition API that sets a new standard in document understanding
- Advanced document processing and OCR capabilities
- Enterprise knowledge base integration

**File Support:** PDFs, images, documents with OCR capabilities
**Requirements:** Various pricing tiers available

**Best for:** Document-heavy workflows requiring advanced OCR and European data residency

***

## **Quick Deployment Guide for TSUKUYOMI**

### **Easiest Setup (Recommended):**
1. **Claude Projects** - Upload all .tsukuyomi files directly
2. Enter: "Initialise Amaterasu" or provide your data
3. Framework auto-activates with full functionality

### **Alternative Platforms:**
- **ChatGPT Projects:** Upload files, create project-specific instructions
- **Gemini Gems:** Create custom Gem with TSUKUYOMI files as knowledge base  
- **Copilot Studio:** Build custom agent with TSUKUYOMI modules as knowledge sources
- **Perplexity Pro:** Upload for research-focused intelligence analysis

### **Key Considerations:**
- **File Limits:** Vary by platform (Claude: context window, Gemini: 10 files, etc.)
- **Persistence:** Most platforms retain project knowledge across sessions
- **Cost:** Free tiers available but paid plans recommended for full functionality
- **Integration:** Consider your existing tool ecosystem

//AMATERASU: TSUKUYOMI's modular architecture ensures compatibility across these platforms, though Claude Projects provides optimal analytical alignment with the framework's intelligence-focused design.

***
![](https://i.ibb.co/tTm24Nts/Shimazu-Systems-S.png)

