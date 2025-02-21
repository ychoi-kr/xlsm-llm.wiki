The `LLM_REVIEW_TRANSLATION` function evaluates a translated text by comparing it to the original text. It provides feedback on **accuracy, grammar, fluency, and overall quality**, helping users refine translations before finalizing them.  

#### **Usage Format**  
```
=LLM_REVIEW_TRANSLATION(originalText, translatedText, [focus], [temperature], [maxTokens], [model], [base_url], [show_think], [api_key])
```

#### **How It Works**  
- Compares `originalText` and `translatedText`, highlighting potential **errors, unnatural phrasing, and areas for improvement**.  
- If no `focus` is provided, the function performs a **balanced review** covering all aspects of translation quality.  
- If a `focus` is specified, the function prioritizes aspects such as **terminology consistency, cultural appropriateness, tone, or readability** based on the provided keyword.  
- The function can work with **both local and cloud-based LLMs** by specifying a `base_url` and `model`.

#### **Examples**  
##### **General Translation Review**
```
=LLM_REVIEW_TRANSLATION(A1, B1)
```
➡ *Reviews the translation in B1 based on the original text in A1, checking for overall accuracy and fluency.*  

##### **Focused Review (e.g., Fluency)**
```
=LLM_REVIEW_TRANSLATION(A1, B1, "fluency")
```
➡ *Prioritizes fluency while reviewing the translation.*  

##### **Using a Local LLM**
```
=LLM_REVIEW_TRANSLATION(A1, B1, "technical terminology", , , "mistral-7b-instruct", "http://localhost:1234/v1/")
```
➡ *Uses a local LLM to review the translation with a focus on technical terminology.*  

#### **Additional Notes**
- If the response contains **line breaks**, enable text wrapping in the Excel cell by selecting **Format Cells > Alignment > Wrap Text**.  
- If using a **cloud-based API**, the function can retrieve the API key from the relevant environment variable if not provided explicitly.  
- Works with models like **GPT-4, Gemini, Upstage Solar, Mistral, Qwen, and more**, depending on the specified `model` and `base_url`.

---

This function is useful for **proofreading translations, ensuring consistency, and refining AI-generated translations** before use in professional or business contexts. 🚀