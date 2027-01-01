# <img src="https://iam-weijie.github.io/wave/hand-emoji.svg" alt="Animated Emoji" width="50" height="50">  Hey there, I'm Kirtan. Nice to meet you
**AI Engineer · Platform Engineering · Applied ML**

I'm an AI Engineer who enjoys building things end-to-end — not just models, but the software systems around them. My work spans applied machine learning, LLM-powered applications, and backend engineering. I enjoy working across the stack, from experimenting with models to building the APIs, integrations, and infrastructure that make them useful in the real world.

I don't really care about hype. I care about what works. Sometimes that's a well-engineered XGBoost pipeline. Sometimes it's an LLM-powered system with retrieval, agents, and carefully designed workflows. The interesting part is understanding the problem, choosing the right approach, and making the whole thing work reliably.

I've spent quite some time exploring systems that work with language - from NLP and retrieval pipelines to conversational and real-time voice AI. I'm particularly interested in how these systems interact with the rest of the software ecosystem, rather than treating AI as an isolated component.

Outside of code, I tend to go down rabbit holes.

I enjoy breaking down AI research papers to understand what's actually new versus what's just repackaged. I also spend time reading about geopolitics - mostly because complex systems fascinate me, whether they're models or the real world.

And yeah, LeetCode is still my version of a daily workout. Some people lift weights; I debug edge cases.

I've also been learning Russian (slowly 😅). It's a frustrating but interesting journey, and it makes you appreciate just how nuanced language really is.

## What I Work On

01. **Machine Learning & Data Science**

    From classical machine learning and statistical methods to deep learning, NLP, computer vision and data-driven problem solving.

02. **Generative AI & Intelligent Systems**

    LLM applications, retrieval-augmented generation, AI agents, conversational systems and voice interfaces. Exploring how these technologies can be used to build useful, reliable applications.

03. **Software & Backend Engineering**

    Backend architecture, API development, asynchronous programming, databases, distributed systems and building software that scales beyond a prototype.

04. **Cloud & Systems Infrastructure**

    Cloud computing, containerization, deployment workflows, system observability, messaging systems and the infrastructure behind modern applications.

## Selected Work

### Professional Experience

#### Conversational AI & Backend Systems

Contributed to the development of conversational AI applications and their supporting backend infrastructure, with an emphasis on real-time interactions, asynchronous processing and scalable service integrations.

- **Backend Platform Development:** Developed features for a multi-tenant conversational platform using FastAPI, PostgreSQL and Redis, supporting lead management,third party integration (CRM-ERPs) and voice-agent workflows.
- **Real-time Voice AI:** Built voice-agent applications using Pipecat, Sarvam STT/TTS and Gemini Live, integrating real-time speech processing, LLM interactions and WebSocket-based communication.
- **Asynchronous Processing:** Implemented event-driven data flows using Redis Streams and PostgreSQL, handling conversation-related processing and persistence.
- **Cloud Integration:** Worked with AWS services including ECS, Fargate, RDS, S3 and supporting infrastructure for application deployment and conversation recording storage.

**Technologies:** Python · FastAPI · Pipecat · Sarvam AI · Gemini Live · PostgreSQL · Redis · AWS · Docker

#### Appointment Management System

Worked on an appointment management and automation system that connected scheduling workflows with external communication services.

- **Workflow Automation:** Developed automated appointment workflows using n8n.
- **Calendar Integration:** Integrated Google Calendar to manage appointment scheduling and availability.
- **Messaging Integration:** Connected WhatsApp APIs to support appointment-related communication and notifications.
- **Human-in-the-Loop:** Implemented Human in the Loop for the system such that a human can take over in the event agent isn't able to process the query. 

**Technologies:** n8n · Google Calendar API · WhatsApp API · Redis

#### Additional Contribution

**Docker Build-Time Optimization**

Contributed to a cross-team effort to improve Docker image build performance, helping reduce build times from approximately **12 minutes to 3–5 minutes**.

### Personal Projects

### ModernBERT — IT Support Ticket Triage

[**Ticket Triage**](https://github.com/KirtanG/Ticket_Triage)

Fine-tuned ModernBERT for 8-class IT support ticket classification, covering the training pipeline through to API deployment. Exported the model to FP16 ONNX for CPU inference, reducing memory requirements by 2× without sacrificing accuracy.

Built a FastAPI inference service with single and batch prediction endpoints, alongside a Gradio interface. Experiment tracking and model evaluation were handled through MLflow and DagsHub.

**Technologies:** Python · PyTorch · Hugging Face Transformers · ModernBERT · ONNX Runtime · FastAPI · MLflow · Docker

### Credit Card Fraud Detection API

[**Credit Card Fraud Detection API**](https://github.com/KirtanG/Credit_Card_Fraud_Detection_API)

Developed an XGBoost-based fraud detection system for a highly imbalanced transaction dataset, using SMOTE to address minority-class representation. Built a FastAPI service for individual and batch inference, with preprocessing artifacts and model loading managed through the application lifecycle.

Includes versioned REST endpoints, input validation, health monitoring, and a lightweight web interface for interacting with the model.

**Technologies:** Python · XGBoost · Scikit-learn · SMOTE · FastAPI · Pandas · Docker

## Technical Toolkit

<table align="center">
  <tr>
    <td align="center" valign="top" width="50%">
      <h3>01 · Languages</h3>
      <img src="./icons/python.svg" width="56" alt="Python">
      <img src="./icons/cpp.svg" width="56" alt="C++">
      <img src="./icons/javascript.svg" width="56" alt="JavaScript">
    </td>
    <td align="center" valign="top" width="50%">
      <h3>02 · Machine Learning</h3>
      <img src="./icons/numpy.svg" width="56" alt="NumPy">
      <img src="./icons/pandas.svg" width="56" alt="Pandas">
      <img src="./icons/matplotlib.svg" width="56" alt="Matplotlib">
      <img src="./icons/seaborn.svg" width="56" alt="Seaborn">
      <img src="./icons/sklearn.svg" width="56" alt="Scikit-learn">
      <img src="./icons/xgb.svg" width="56" alt="XGBoost">
      <img src="./icons/pytorch.svg" width="56" alt="PyTorch">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <h3>03 · Generative AI</h3>
      <img src="./icons/langchain.svg" width="56" alt="LangChain">
      <img src="./icons/langgraph.svg" width="56" alt="LangGraph">
      <img src="./icons/langsmith.svg" width="56" alt="LangSmith">
      <img src="./icons/qdrant.svg" width="56" alt="Qdrant">
    </td>
    <td align="center" valign="top" width="50%">
      <h3>04 · Backend</h3>
      <img src="./icons/fastapi.svg" width="56" alt="FastAPI">
      <img src="./icons/flask.svg" width="56" alt="Flask">
      <img src="./icons/gradio.svg" width="56" alt="Gradio">
      <img src="./icons/html5.svg" width="56" alt="HTML5">
      <img src="./icons/css3.svg" width="56" alt="CSS3">
      <img src="./icons/bootstrap.svg" width="56" alt="Bootstrap">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <h3>05 · Data &amp; Messaging</h3>
      <img src="./icons/postgresql.svg" width="56" alt="PostgreSQL">
      <img src="./icons/mongodb.svg" width="56" alt="MongoDB">
      <img src="./icons/redis.svg" width="56" alt="Redis">
      <img src="./icons/rabbitmq.svg" width="56" alt="RabbitMQ">
    </td>
    <td align="center" valign="top" width="50%">
      <h3>06 · Infrastructure</h3>
      <img src="./icons/linux.svg" width="56" alt="Linux">
      <img src="./icons/docker.svg" width="56" alt="Docker">
      <img src="./icons/git.svg" width="56" alt="Git">
      <img src="./icons/github.svg" width="56" alt="GitHub">
      <img src="./icons/vs_code.svg" width="56" alt="VS Code">
      <img src="./icons/jupyter.svg" width="56" alt="Jupyter">
    </td>
  </tr>
</table>

<hr/>

### 🔗 Connect with me

**Let's connect and collaborate on exciting projects!**


<a href="mailto:kirtangoswami97@gmail.com" style="color: inherit; text-decoration: none;">
    <img src="./icons/gmail.svg" width="75" height="75" alt="mail">&nbsp;
</a>
<a href="http://www.linkedin.com/in/kirtan-goswami" style="color: inherit; text-decoration: none;">
    <img src="./icons/linkedin.svg" width="75" height="75" alt="html">&nbsp
</a>
<a href="https://discord.com/users/1022056952802594857" style="color: inherit; text-decoration: none;">
    <img src="./icons/discord.svg" width="75" height="75" alt="html">&nbsp
</a>

<hr/>
