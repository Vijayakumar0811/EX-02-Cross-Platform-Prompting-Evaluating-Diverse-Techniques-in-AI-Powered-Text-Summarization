
# EX-02 – Cross-Platform Prompting: Evaluating Diverse Techniques in AI-Powered Text Summarization
### NAME: VIJAYAKUMAR S
### REG NO: 212224040359
## AIM

To analyze and compare various prompting techniques, including Zero-shot, Few-shot, Chain-of-Thought, and Role-based prompting, across multiple AI platforms such as ChatGPT, Gemini, Claude, and Microsoft Copilot. The objective is to identify the most effective combination for generating accurate, coherent, and student-friendly summaries of technical articles.

## SCENARIO

An educational content development team wants to simplify technical research articles for undergraduate students. The task is to summarize an approximately 500-word article titled **"The Basics of Blockchain Technology"** using different AI platforms and prompting methods.

The generated summaries are evaluated based on five important factors:

- **Accuracy:** Correctness of the information presented.
- **Coherence:** Logical arrangement and smooth flow of ideas.
- **Simplicity:** Ease of understanding for undergraduate students.
- **Speed:** Time required to generate the summary.
- **User Experience:** Ease of interaction and quality of the platform.

## ALGORITHM

### 1. Article Selection and Preparation

- Choose a technical article of approximately 500 words about Blockchain Technology.
- Ensure that the article covers blockchain concepts, decentralized networks, cryptographic security, transaction processing, advantages, and real-world applications.
- Use the same article across all AI platforms to maintain consistency.

### 2. Selection of Prompting Techniques

Choose four different prompting techniques to generate summaries.

- **Zero-shot Prompting:** Provide a direct instruction to summarize the article without giving examples.

  **Prompt:** "Summarize the following article about blockchain technology in approximately 100 words using simple language suitable for undergraduate students."

- **Few-shot Prompting:** Provide sample summarization examples to guide the AI in generating the expected output.

  **Prompt:** "Here are two examples of short summaries. Follow the same writing style and summarize the given article about blockchain technology."

- **Chain-of-Thought Prompting:** Ask the AI to identify the important concepts and organize them before producing the final summary.

  **Prompt:** "Identify the main concepts, working principles, benefits, and limitations of blockchain technology. Organize these points logically and produce a concise summary."

- **Role-based Prompting:** Assign a specific professional role to the AI to improve the relevance and clarity of its response.

  **Prompt:** "Act as a computer science professor and explain the basics of blockchain technology in a simple and engaging way for first-year engineering students."

### 3. Execution Across AI Platforms

- Select four AI platforms: ChatGPT, Google Gemini, Claude, and Microsoft Copilot.
- Submit the same article to each platform.
- Apply all four prompting techniques wherever possible.
- Collect the generated summaries and store them separately.
- Observe the differences in response quality and generation time.

### 4. Evaluation of Generated Summaries

Evaluate each generated summary using the following parameters:

- **Accuracy:** Check whether the important technical concepts are represented correctly.
- **Coherence:** Examine the logical flow and connection between sentences.
- **Simplicity:** Determine whether beginners can easily understand the explanation.
- **Speed:** Measure the approximate time taken to generate the response.
- **User Experience:** Evaluate the platform's interface, accessibility, and response presentation.

### 5. Performance Scoring

- Assign scores from 1 to 5 for each evaluation parameter.
- Use 1 for Poor and 5 for Excellent.
- Record the scores in a comparison table.
- Calculate the average score for each platform and prompting technique.

**Average Score:**

Average = (Accuracy + Coherence + Simplicity + Speed + User Experience) / 5

### 6. Comparative Analysis

- Compare the performance of all four AI platforms.
- Identify which prompting technique produces the clearest and most accurate summary.
- Examine the strengths and weaknesses of each platform.
- Determine the best-performing combination based on the overall average score.

### 7. Final Observation

- Identify the most effective prompting technique for educational text summarization.
- Record the results and observations.
- Recommend the best AI platform and prompting strategy for generating student-friendly summaries.

## RESULT

The experiment was conducted to compare four AI platforms using different prompting techniques for summarizing blockchain technology.

### Platform 1: ChatGPT (OpenAI)

#### Zero-shot Prompt

**Prompt:** "Summarize the basics of blockchain technology in simple language for undergraduate students."

**Generated Summary:**

Blockchain is a digital record-keeping system that stores information across multiple computers. Data is grouped into blocks, and each block is connected to the previous one using cryptographic techniques. This makes the information secure and difficult to modify. Blockchain operates without depending on a central authority and is commonly used in cryptocurrencies, supply chain management, and digital identity systems. However, challenges such as scalability, energy consumption, and regulatory issues still exist.

#### Few-shot Prompt

**Prompt:** "Study the given example summaries and follow their style to summarize the article on blockchain technology."

**Generated Summary:**

Blockchain is a decentralized digital ledger that records transactions securely across a network of computers. Each block contains transaction data and is linked to previous blocks through cryptographic hashes. This structure provides transparency, security, and data integrity. Blockchain is widely used in cryptocurrency, healthcare, banking, and supply chain management. Despite its advantages, it faces challenges related to transaction speed, scalability, and energy consumption.

#### Chain-of-Thought Prompt

**Prompt:** "Identify the major concepts of blockchain technology, organize them logically, and provide a concise summary."

**Generated Summary:**

Blockchain technology works through a distributed network where multiple computers maintain identical records. Transactions are grouped into blocks, verified through consensus mechanisms, and linked using cryptographic hashes. This process makes unauthorized modifications difficult. Blockchain eliminates the need for certain intermediaries and supports applications such as digital currencies, smart contracts, and supply chain tracking. Its major limitations include scalability, transaction costs, and energy requirements.

#### Role-based Prompt

**Prompt:** "Act as a computer science professor and explain blockchain technology to beginners using a simple real-world analogy."

**Generated Summary:**

Imagine a digital notebook shared among many people. Whenever someone makes a transaction, the information is added to the notebook, and everyone receives an updated copy. Nobody can secretly change the previous records because the information is protected using cryptography. This is the basic idea behind blockchain. It helps people exchange information securely and is useful in digital payments, healthcare, and product tracking. However, it may require considerable computing resources and can sometimes process transactions slowly.

### Platform 2: Google Gemini

**Strength:** Provides well-organized explanations and connects technical concepts with practical examples.

#### Few-shot Prompt

**Generated Summary:**

Blockchain is a shared digital database that stores information in connected blocks. Each block contains verified transactions and a cryptographic link to the previous block. Since multiple computers maintain the ledger, the system does not depend on a single controlling authority. It is useful for cryptocurrencies, digital contracts, and supply chain management. Its main challenges include scalability, energy consumption, and transaction processing speed.

### Platform 3: Claude (Anthropic)

**Strength:** Produces natural-language explanations with good readability and clarity.

#### Role-based Prompt

**Generated Summary:**

Think of blockchain as a shared digital record book that is maintained by many computers instead of one organization. Every new transaction is verified and stored in a block connected to earlier records. Cryptography protects these records, making unauthorized changes difficult. This technology is useful in digital currencies, healthcare records, and tracking products. Although it offers transparency and security, it also faces challenges such as scalability, speed, and energy consumption.

### Platform 4: Microsoft Copilot

**Strength:** Generates short and direct summaries with minimal unnecessary information.

#### Zero-shot Prompt

**Generated Summary:**

Blockchain is a digital technology used to record transactions securely across multiple computers. Information is stored in connected blocks, making unauthorized changes difficult. It is mainly used in cryptocurrencies but also supports banking, healthcare, and supply chain applications. Its benefits include transparency and security, while its limitations include processing speed, scalability, and energy usage.

## FINAL RESULT AND OBSERVATION

The experiment demonstrated that different prompting techniques produce different summarization results across AI platforms.

The following observations were made:

- **Best Accuracy:** ChatGPT Few-shot and Claude Role-based produced informative summaries covering the major blockchain concepts.
- **Best Coherence:** Gemini Few-shot provided a well-organized explanation with a logical flow.
- **Best Simplicity:** ChatGPT Role-based and Claude Role-based generated beginner-friendly explanations using simple analogies.
- **Best Speed:** Microsoft Copilot Zero-shot produced a concise response with minimal prompting.
- **Best User Experience:** ChatGPT and Gemini offered convenient interactions and clearly presented responses.

### Comparative Evaluation Table

| **Platform** | **Prompting Technique** | **Accuracy** | **Coherence** | **Simplicity** | **Speed** | **User Experience** |
| ------------ | ---------------------- | ------------ | ------------- | -------------- | --------- | ------------------- |
| ChatGPT      | Zero-Shot              | High         | Very Good     | Excellent      | Very Fast | Excellent           |
| ChatGPT      | Few-Shot               | Excellent    | Excellent     | Very Good      | Fast      | Excellent           |
| ChatGPT      | Chain-of-Thought       | Excellent    | Excellent     | Good           | Fast      | Excellent           |
| ChatGPT      | Role-Based             | Excellent    | Excellent     | Excellent      | Fast      | Excellent           |
| Gemini       | Zero-Shot              | Good         | Good          | Good           | Fast      | Very Good           |
| Gemini       | Few-Shot               | Very High    | Excellent     | Very Good      | Fast      | Very Good           |
| Gemini       | Chain-of-Thought       | Excellent    | Excellent     | Very Good      | Moderate  | Very Good           |
| Gemini       | Role-Based             | Excellent    | Excellent     | Excellent      | Fast      | Very Good           |
| Claude AI    | Zero-Shot              | Very Good    | Very Good     | Excellent      | Fast      | Very Good           |
| Claude AI    | Few-Shot               | Very High    | Excellent     | Very Good      | Moderate  | Very Good           |
| Claude AI    | Chain-of-Thought       | Excellent    | Excellent     | Very Good      | Moderate  | Excellent           |
| Claude AI    | Role-Based             | Excellent    | Excellent     | Excellent      | Fast      | Excellent           |
| Copilot      | Zero-Shot              | Good         | Good          | Very Good      | Very Fast | Good                |
| Copilot      | Few-Shot               | Good         | Very Good     | Good           | Fast      | Good                |
| Copilot      | Chain-of-Thought       | Very Good    | Very Good     | Good           | Moderate  | Good                |
| Copilot      | Role-Based             | Good         | Good          | Excellent      | Fast      | Very Good           |
### Conclusion

The comparative analysis indicates that **Role-based Prompting with ChatGPT and Claude** achieved the highest overall average score of 4.8 in this illustrative evaluation. Role-based prompting helped generate simple explanations and practical examples that are suitable for undergraduate students.

Few-shot prompting also performed effectively by improving consistency and maintaining the expected summarization style. Zero-shot prompting was useful for generating quick summaries, while structured reasoning instructions helped organize technical information.

Therefore, the experiment concludes that selecting an appropriate prompting technique significantly improves AI-powered text summarization. Role-based prompting is a suitable choice for creating clear, understandable, and informative educational content.
