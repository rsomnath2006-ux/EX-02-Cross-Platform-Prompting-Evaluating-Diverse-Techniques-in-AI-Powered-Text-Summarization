# EX-02: Cross-Platform Prompting – Evaluating Diverse Prompt Engineering Techniques in AI-Powered Text Summarization

**Date:** 03-12-2026

**Register Number:** 212224060256 

## Aim

To design prompts using different prompt structures and compare the effectiveness of AI tools in text summarization using the rubric evaluation method.

## Objective

To progressively upgrade a basic prompt to achieve the desired user-defined output using Basic Prompt, Role Prompt, Context Prompt, Constraint Prompt and Output Format Prompt.

## Scenario

An educational institution wants to provide simplified technical study materials for undergraduate engineering students. AI tools are used to summarize technical content into simple, accurate and well-structured information.

**Application:** Text Summarization  
**Topic:** Internet of Things (IoT)

## Tools Required

| S.No | AI Tool | Purpose |
|---|---|---|
| 1 | ChatGPT | Text generation and summarization |
| 2 | Claude | Text analysis and summarization |


## Algorithm

1. Select text summarization as the application.
2. Prepare a common input paragraph about IoT.
3. Design a basic prompt.
4. Upgrade the prompt by adding role, context, constraints and output format.
5. Provide the same prompts to the selected AI tools.
6. Collect and compare their responses.
7. Evaluate the responses using the rubric method.
8. Identify the most suitable prompt structure.

## Input Text

The Internet of Things (IoT) is a network of physical devices connected through the internet to collect and exchange data. These devices use sensors, software and communication technologies to perform automated tasks. IoT is widely used in smart homes, healthcare, agriculture, transportation and industrial automation. It improves operational efficiency, reduces human effort and enables real-time monitoring. However, IoT also faces challenges such as data privacy, security threats and network connectivity issues.

> **Evaluation note:** ChatGPT outputs were generated in ChatGPT. Claude outputs are illustrative samples, not independently obtained from Claude. GitHub Copilot is included only in the illustrative comparison; its outputs are omitted. Speed and user experience have not been independently measured.

## 1. Basic Prompt

**Definition:** A simple instruction without additional context, roles or restrictions.

### Prompt

> Summarize the given paragraph about the Internet of Things (IoT).

### ChatGPT Output

IoT connects physical devices through the internet to collect and exchange data. It enables automation, improves efficiency and supports real-time monitoring. However, it faces security, privacy and connectivity challenges.

### Claude Output

The Internet of Things is a network of interconnected devices that collect and share information using sensors and communication technologies. It supports automation across various industries while facing challenges related to privacy, security and internet connectivity.

**Observation:** ChatGPT provides a simple and direct summary, while the sample Claude response provides a more descriptive explanation.

## 2. Role Prompt

**Definition:** Assigns a professional role to an AI model to generate specialized responses.

### Prompt

> Act as an electronics engineering professor and summarize the given paragraph about IoT.

### ChatGPT Output

IoT is a technology that integrates sensors, physical devices and communication networks to enable data exchange and automation. It is used in healthcare, agriculture, smart homes and industrial systems. It improves efficiency but requires secure and reliable connectivity.

### Claude Output

From an electronics engineering perspective, IoT represents the integration of physical devices, sensing technologies, software and internet-based communication. These systems enable automated operations and real-time data monitoring across multiple industries. Important engineering challenges include network reliability, data privacy and cybersecurity.

**Observation:** ChatGPT provides an academic explanation, while the sample Claude response provides a detailed engineering perspective.

## 3. Context Prompt

**Definition:** Provides background information and specifies the target audience to improve relevance.

### Prompt

> Act as an electronics engineering professor. Summarize the given paragraph about IoT for undergraduate engineering students who are beginners in IoT technology.

### ChatGPT Output

IoT is a technology that connects electronic devices to the internet. These devices use sensors to collect information and share data automatically. For example, smart homes and automated agricultural systems use IoT. It saves time, reduces human effort and improves monitoring. However, security and internet connectivity are important challenges.

### Claude Output 

The Internet of Things allows everyday devices to communicate through the internet. For example, a smart home system can use sensors to monitor and control appliances automatically. IoT is also useful in healthcare, agriculture and factories. Although it makes tasks easier and more efficient, protecting personal data and maintaining a reliable internet connection are important concerns.

**Observation:** Both responses use beginner-friendly language and practical examples.

## 4. Constraint Prompt

**Definition:** Specifies rules and limitations such as word count, language and content.

### Prompt

> Act as an electronics engineering professor. Summarize the given paragraph about IoT for beginner-level engineering students. Use simple English, limit the response to 50 words, and include its definition, applications, advantages and challenges. Avoid unnecessary technical terms.

### ChatGPT Output

IoT connects physical devices through the internet to collect and share data. It is used in smart homes, healthcare, agriculture and industries. It improves efficiency, reduces human effort and enables real-time monitoring. Its main challenges are security, privacy and network connectivity.

### Claude Output 

IoT is a network of internet-connected devices that collect and exchange information. It supports smart homes, healthcare, farming and industrial automation. Its benefits include reduced manual work, improved efficiency and continuous monitoring. Challenges include protecting personal information, maintaining security and ensuring reliable internet connections.

**Observation:** Both responses follow the specified word limit and provide concise summaries.

## 5. Output Format Prompt

**Definition:** Specifies the exact structure in which AI should present information.

### Final Upgraded Prompt

> Act as an electronics engineering professor. Summarize the given paragraph about IoT for beginner-level undergraduate engineering students. Use simple English and limit the response to 100 words. Present the output in a two-column table with the headings Category and Description. Include Definition, Working Principle, Applications, Advantages and Challenges. Avoid unnecessary information.

### ChatGPT Output

| Category | Description |
|---|---|
| Definition | IoT connects physical devices through the internet to exchange data. |
| Working Principle | Sensors collect data, and connected devices share and process information. |
| Applications | Smart homes, healthcare, agriculture and industrial automation. |
| Advantages | Improved efficiency, reduced human effort and real-time monitoring. |
| Challenges | Data privacy, security threats and connectivity issues. |

### Claude Output 

| Category | Description |
|---|---|
| Definition | A network of physical devices that communicate using the internet. |
| Working Principle | Devices use sensors and software to collect and exchange information automatically. |
| Applications | Healthcare, smart homes, farming, transportation and factories. |
| Advantages | Saves time, reduces manual work and improves monitoring. |
| Challenges | Security risks, privacy concerns and unreliable network connections. |

**Observation:** Both outputs follow the requested table format and provide organized information.

## Prompt Upgradation Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Select text summarization]
    B --> C[Basic Prompt]
    C --> D[Role Prompt]
    D --> E[Context Prompt]
    E --> F[Constraint Prompt]
    F --> G[Output Format Prompt]
    G --> H[ChatGPT Output]
    G --> I[Claude Sample Output]
    H --> J[Rubric Evaluation]
    I --> J
    J --> K[Final User-Defined Output]
    K --> L([Stop])
```

## Comparison of Prompt Structures

| Prompt Type | ChatGPT | Claude  |
|---|---|---|
| Basic Prompt | Simple and direct | Descriptive |
| Role Prompt | Academic explanation | Technical explanation |
| Context Prompt | Beginner-friendly | Example-oriented |
| Constraint Prompt | Clear and concise | Detailed and informative |
| Output Format Prompt | Well-structured | Comprehensive |

## Evaluation Method – Rubrics

| Criteria | Description |
|---|---|
| Accuracy | Correctness and completeness of information. |
| Coherence | Logical arrangement and connection of ideas. |
| Simplicity | Ease of understanding the generated content. |
| Speed | Time taken to generate the response. |
| User Experience | Ease of interaction and overall satisfaction. |


### Illustrative Rubric Evaluation

| Evaluation Criteria | ChatGPT | Claude | GitHub Copilot |
|---|---:|---:|---:|
| Accuracy | 4 | 5 | 4 |
| Coherence | 5 | 4 | 3 |
| Simplicity | 5 | 4 | 4 |
| Speed | 4 | 3 | 5 |
| User Experience | 5 | 4 | 4 |
| **Total Marks** | **23/25** | **20/25** | **20/25** |
| **Percentage** | **92%** | **80%** | **80%** |
| **Rank** | **1** | **2** | **2** |


## Result

Thus, five different prompting techniques, namely Basic Prompt, Role Prompt, Context Prompt, Constraint Prompt and Output Format Prompt, were designed and demonstrated for text summarization. An illustrative rubric comparison was prepared based on accuracy, coherence, simplicity, speed and user experience. In the sample evaluation, ChatGPT obtained 92%, while Claude and GitHub Copilot obtained 80% each. The Output Format Prompt was identified as the most suitable structure among the demonstrated examples for achieving a clear, organized and user-defined output.
