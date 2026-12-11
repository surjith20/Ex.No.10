# EXPERIMENT: AI-Based Smart Agriculture Advisor Using Prompt Engineering

## AIM

To design and develop an AI-Based Smart Agriculture Advisor using Prompt Engineering techniques, including prompt design, prompt iteration, AI output evaluation and ethical considerations.

## DOMAIN

- Engineering Domain: Agriculture and Artificial Intelligence
- Project Title: AI-Based Smart Agriculture Advisor
- Technology: Generative AI and Large Language Models
- Tool Used: ChatGPT

## 1. PROBLEM STATEMENT

Farmers face several challenges in selecting suitable crops, managing irrigation, identifying plant diseases and improving agricultural productivity.

Traditional agricultural consultation may not always be accessible to farmers in rural areas.

The proposed AI-Based Smart Agriculture Advisor provides agricultural recommendations based on soil type, temperature, climatic conditions and water availability using effective Prompt Engineering techniques.

## 2. OBJECTIVES

- Recommend suitable crops based on soil and climatic conditions.
- Provide effective irrigation management suggestions.
- Assist farmers in identifying possible crop diseases.
- Improve AI-generated responses through prompt iteration.
- Promote sustainable agricultural practices.
- Reduce unnecessary consumption of water and fertilizers.

## 3. SYSTEM ARCHITECTURE

```mermaid
graph TD
A[Farmer or User] --> B[Input Collection]
B --> C[Prompt Design]
C --> D[Generative AI Model]
D --> E[AI Output Evaluation]
E --> F{Is Output Satisfactory?}
F -->|No| G[Prompt Refinement]
G --> C
F -->|Yes| H[Final Agricultural Recommendations]
```

## 4. ALGORITHM

Step 1: Start the process.

Step 2: Identify the agricultural problem.

Step 3: Collect information about soil type, temperature, location and water availability.

Step 4: Design an initial basic prompt.

Step 5: Submit the prompt to the AI model.

Step 6: Analyse the generated response.

Step 7: Refine the prompt using role, context, constraints and output formatting techniques.

Step 8: Evaluate the accuracy, relevance and completeness of the response.

Step 9: Check ethical and safety considerations.

Step 10: Generate the final agricultural recommendations.

Step 11: Display the output to the user.

Step 12: Stop the process.

## 5. PROMPT DESIGN AND PROMPT REPOSITORY

### Prompt 1: Basic Prompt

**Input Prompt:**

Suggest suitable crops for farming.

**Sample AI Output:**

Rice, wheat, maize, cotton and groundnut are commonly cultivated crops.

**Limitation:**

The response is generic and does not consider soil type, climate or water availability.

---

### Prompt 2: Role-Based Prompt

**Input Prompt:**

Act as an agricultural expert and recommend suitable crops for farmers in South India.

**Sample AI Output:**

Rice, groundnut, millets, maize and pulses are potential crops for South Indian agricultural conditions.

**Improvement:**

The response becomes more domain-specific and geographically relevant.

---

### Prompt 3: Context-Based Prompt

**Input Prompt:**

Act as an agricultural expert. A farmer in Andhra Pradesh has red soil, limited water availability and an average temperature of 30 degrees Celsius.

Recommend suitable crops and explain the reasons for selecting them.

**Sample AI Output:**

| Crop | Reason |
|---|---|
| Groundnut | Suitable for well-drained red soil |
| Finger Millet | Relatively drought tolerant |
| Pigeon Pea | Suitable for rain-fed agriculture |
| Pearl Millet | Relatively low water requirement |

**Improvement:**

The response considers specific environmental conditions.

---

### Prompt 4: Constraint-Based Prompt

**Input Prompt:**

Act as a sustainable agriculture advisor.

Recommend four crops suitable for red soil and limited water availability in Andhra Pradesh.

Follow these constraints:

- Recommend relatively drought-tolerant crops.
- Avoid water-intensive crops.
- Suggest affordable farming practices.
- Promote environmentally friendly methods.
- Avoid unsupported yield predictions.

**Sample AI Output:**

| Crop | Water Requirement | Suggested Practice |
|---|---|---|
| Groundnut | Low to moderate | Mulching |
| Finger Millet | Relatively low | Rainwater conservation |
| Pearl Millet | Relatively low | Efficient irrigation |
| Pigeon Pea | Low to moderate | Intercropping |

**Improvement:**

The response follows specific constraints and promotes sustainable farming.

---

### Prompt 5: Output Format Prompt

**Input Prompt:**

Act as a professional agricultural advisor.

Recommend suitable crops for a farmer in Andhra Pradesh with red soil, limited water availability and an average temperature of 30 degrees Celsius.

Present the recommendations in a table containing:

1. Crop Name
2. Water Requirement
3. Soil Suitability
4. Recommended Farming Practice
5. Benefits

Mention any missing information required for reliable recommendations.

**Sample AI Output:**

| Crop | Water Requirement | Soil Suitability | Farming Practice | Benefits |
|---|---|---|---|---|
| Groundnut | Low to moderate | Well-drained red soil | Mulching | Oilseed production |
| Finger Millet | Relatively low | Suitable red soil | Rainwater conservation | Nutritional value |
| Pearl Millet | Relatively low | Well-drained soil | Efficient irrigation | Drought tolerance |
| Pigeon Pea | Low to moderate | Well-drained red soil | Intercropping | Nitrogen fixation |

Additional information required includes soil pH, rainfall, sowing season and local market conditions.

**Improvement:**

The response is structured, readable and easy to understand.

## 6. PROMPT ITERATION

Prompt iteration is the process of continuously refining prompts to improve the quality of AI-generated responses.

| Iteration | Prompt Technique | Observation |
|---|---|---|
| Iteration 1 | Basic Prompt | General recommendations |
| Iteration 2 | Role-Based Prompt | Domain-specific recommendations |
| Iteration 3 | Context-Based Prompt | Environment-specific recommendations |
| Iteration 4 | Constraint-Based Prompt | More focused and sustainable recommendations |
| Iteration 5 | Output Format Prompt | Structured and actionable recommendations |

The final prompt combines role, context, constraints and output formatting to generate a more useful response.

## 7. FINAL OPTIMIZED PROMPT

Act as an experienced agricultural expert and sustainable farming advisor.

A farmer in Andhra Pradesh has the following conditions:

- Soil Type: Red Soil
- Temperature: 30 degrees Celsius
- Water Availability: Limited
- Budget: Low
- Objective: Sustainable crop production

Perform the following tasks:

1. Recommend four suitable crops.
2. Explain the suitability of each crop.
3. Suggest efficient irrigation methods.
4. Recommend sustainable soil management practices.
5. Identify potential agricultural challenges.
6. Provide preventive measures.
7. Identify missing information needed for reliable advice.

Constraints:

- Avoid water-intensive crops.
- Recommend affordable farming techniques.
- Promote environmental sustainability.
- Do not provide misleading or unsupported information.
- Use simple and understandable language.
- Present the recommendations in a structured table.
- Recommend expert verification before implementation.

## 8. AI OUTPUT EVALUATION

The AI-generated responses are evaluated using the following criteria:

- Relevance
- Clarity
- Completeness
- Practical usefulness
- Safety and reliability

### Illustrative Evaluation Table

Scores are assigned on a scale of 1 to 5 for demonstration purposes.

| Evaluation Criteria | Basic Prompt | Final Optimized Prompt |
|---|---|---|
| Relevance | 2 | 5 |
| Clarity | 3 | 5 |
| Completeness | 2 | 5 |
| Practical Usefulness | 2 | 4 |
| Safety and Reliability | 2 | 4 |
| Total Score | 11/25 | 23/25 |
| Percentage | 44% | 92% |

### Observation

The illustrative evaluation demonstrates that structured and refined prompts can produce more relevant, complete and useful responses compared to basic prompts.

Actual agricultural accuracy must be verified by qualified agricultural experts.

## 9. ETHICAL CONSIDERATIONS

### Accuracy

AI-generated agricultural recommendations should be verified before implementation.

### Data Privacy

Personal and financial information about farmers should be protected.

### Transparency

Users should be informed that recommendations are generated by an AI system.

### Bias

The AI system should provide fair recommendations regardless of geographical location or economic background.

### Environmental Sustainability

The system should promote water conservation, soil protection and responsible fertilizer usage.

### Human Supervision

AI should assist agricultural experts rather than completely replace them.

### Safety

The system should avoid recommending harmful chemicals or unverified pesticide treatments.

## 10. DEMONSTRATION

### Sample User Input

| Parameter | Value |
|---|---|
| Location | Andhra Pradesh |
| Soil Type | Red Soil |
| Temperature | 30 Degrees Celsius |
| Water Availability | Limited |
| Budget | Low |
| Objective | Sustainable Farming |

### Sample AI-Generated Output

| Recommended Crop | Suggested Irrigation | Benefit |
|---|---|---|
| Groundnut | Drip irrigation where feasible | Efficient water usage |
| Finger Millet | Rain-fed cultivation with supplemental irrigation | Drought tolerance |
| Pearl Millet | Supplemental irrigation when required | Lower water demand |
| Pigeon Pea | Irrigation during critical growth stages | Soil fertility improvement through nitrogen fixation |

### Additional Recommendations

- Use organic compost to improve soil quality.
- Apply mulching to reduce water evaporation.
- Implement rainwater harvesting.
- Practise crop rotation and intercropping.
- Monitor crops regularly for pests and diseases.
- Conduct soil testing before selecting crops.
- Consult local agricultural experts before implementation.

## 11. APPLICATIONS

- Smart farming systems
- Agricultural advisory platforms
- Crop recommendation systems
- Irrigation management
- Sustainable agriculture
- Rural agricultural assistance
- Agricultural education and research

## 12. ADVANTAGES

- Provides quick agricultural recommendations.
- Reduces unnecessary water consumption when advice is correctly implemented.
- Supports sustainable farming practices.
- Assists farmers in decision-making.
- Provides structured and understandable information.
- Improves accessibility to agricultural knowledge.

## 13. LIMITATIONS

- AI-generated recommendations may contain inaccuracies.
- Internet connectivity may be required.
- Recommendations depend on the quality of user input.
- Real-time weather and soil conditions may not be available.
- Expert verification is necessary before implementation.

## 14. FUTURE SCOPE

- Integration with IoT-based soil moisture sensors.
- Real-time weather forecasting.
- AI-based crop disease detection using images.
- Voice-based assistance in regional languages.
- Mobile application development.
- Integration with agricultural market price information.
- Automated smart irrigation systems.

## 15. FINAL PRESENTATION

| Slide Number | Content |
|---|---|
| Slide 1 | Project Title |
| Slide 2 | Introduction |
| Slide 3 | Problem Statement |
| Slide 4 | Objectives |
| Slide 5 | System Architecture |
| Slide 6 | Prompt Engineering Techniques |
| Slide 7 | Prompt Repository |
| Slide 8 | Prompt Iteration |
| Slide 9 | AI Output Evaluation |
| Slide 10 | Live Demonstration |
| Slide 11 | Ethical Considerations |
| Slide 12 | Advantages and Limitations |
| Slide 13 | Future Scope |
| Slide 14 | Conclusion |

## 16. DELIVERABLES

- Complete Project Report
- Prompt Repository
- System Architecture and Algorithm
- Prompt Iteration Analysis
- AI Output Evaluation
- Ethical Considerations
- Presentation
- Live AI Demonstration

## 17. CONCLUSION

The AI-Based Smart Agriculture Advisor demonstrates the effective application of Prompt Engineering in the agricultural domain.

By implementing basic, role-based, context-based, constraint-based and output format prompting techniques, the quality of AI-generated recommendations can be improved.

The proposed system supports agricultural decision-making, efficient resource management and sustainable farming practices while emphasizing ethical AI usage and human supervision.

## RESULT

Thus, an AI-Based Smart Agriculture Advisor was designed using Prompt Engineering techniques, and its potential effectiveness was demonstrated through sample prompts, prompt iteration and illustrative AI output evaluation.
