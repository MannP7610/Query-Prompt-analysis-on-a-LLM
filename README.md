# Query-Prompt-analysis-on-a-LLM

## Summary:

*   **Which prompt type gave the most accurate responses?**
    The 'Chain-of-Thought Prompt' yielded the most accurate responses for factual questions, evidenced by the highest average Sentence-BERT similarity score of approximately 0.63.
*   **Which prompt type gave the most creative responses?**
    None of the prompt types consistently elicited truly creative or coherent responses from the `google/flan-t5-small` model.
*   **What are the trade-offs between response length and quality?**
    The 'Chain-of-Thought Prompt' produced the longest responses (average 44 words) and had better factual accuracy, but also incurred the longest response times (average 1.87 seconds). In contrast, the 'Concise Prompt' aimed for brevity but often resulted in responses lacking accuracy or coherence. The 'Contextual Prompt' generated the shortest responses (average 10 words) but was largely ineffective, providing irrelevant or nonsensical output.
*   **What lessons were learned about prompt design for LLMs, especially for smaller models like `google/flan-t5-small`?**
    Explicit instructions, such as those in 'Chain-of-Thought' prompting, are beneficial for improving factual response quality, even if the model's underlying reasoning is not always sound. The `google/flan-t5-small` model struggles to balance conciseness with quality, often sacrificing quality for brevity. Simple contextual cues alone do not significantly enhance the performance of this model. Effective prompting for smaller models requires clear, structured guidance to maximize their limited capabilities, acknowledging that longer prompts may lead to better (though still imperfect) factual responses at the cost of increased processing time.

### Data Analysis Key Findings

*   The `google/flan-t5-small` model (approximately 80 million parameters) was chosen for its suitability for prompt-response tasks due to its instruction-tuned training and encoder-decoder architecture.
*   Four distinct prompt templates were implemented: 'Direct Prompt', 'Contextual Prompt' ('You are an expert AI assistant. {query}'), 'Chain-of-Thought Prompt' ('Let\'s think step by step. {query}'), and 'Concise Prompt' ('{query} Summarize this concisely in two sentences.').
*   **Average Word Count by Prompt Type**:
    *   Chain-of-Thought Prompt: 44.0 words
    *   Concise Prompt: 17.0 words
    *   Direct Prompt: 16.6 words
    *   Contextual Prompt: 10.2 words
*   **Average Response Time by Prompt Type**:
    *   Chain-of-Thought Prompt: 1.87 seconds
    *   Concise Prompt: 0.897 seconds
    *   Direct Prompt: 0.740 seconds
    *   Contextual Prompt: 0.491 seconds
*   Qualitative evaluation revealed that the `google/flan-t5-small` model consistently produced low-quality responses across all prompt types, often lacking fluency, completeness, and factual correctness, with many responses being irrelevant or nonsensical.
*   **Average Sentence-BERT Similarity Score for Factual Questions**:
    *   Chain-of-Thought Prompt: 0.629
    *   Direct Prompt: 0.432
    *   Concise Prompt: 0.409
    *   Contextual Prompt: 0.319
*   The 'Chain-of-Thought Prompt' was identified as the best-performing prompt type for factual questions, achieving the highest average Sentence-BERT similarity score (0.629) with reference answers.
