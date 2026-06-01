# Prompt Engineering Portfolio

**Name:** Ravi Kumar Roy
**Date:** 04-June-2026
**LLM Used:** ChatGPT (GPT-5.5)

---

# Part 1: Prompt Design & Iteration

## 1.1 Scenario A: Technical Explanation

### Goal

Explain the concept of **Recursion** to a 10-year-old child.

### Initial Prompt (V1)

```text
Explain recursion.
```

### LLM Output (V1)

Recursion is a programming technique where a function calls itself repeatedly until a certain condition is met. It is commonly used to solve complex computational problems by breaking them into smaller subproblems.

### Issues with Output

* Too technical for a 10-year-old.
* Introduces programming terminology without explanation.
* No relatable examples.
* Difficult for a child to visualize.

### Refined Prompt (V2)

```text
You are an elementary school teacher.

Explain recursion to a 10-year-old using simple language and a real-life example. Avoid technical jargon.
```

### LLM Output (V2)

Recursion is when something repeats itself in a special way. Imagine looking into two mirrors facing each other. You can see the same image repeating again and again. Recursion works similarly because something keeps repeating until it reaches an ending point.

### Issues with Output

* Simpler than V1.
* Mirror example is useful but still somewhat abstract.
* Could be more engaging and story-driven.

### Final Prompt (V3)

```text
You are a creative teacher speaking to curious 10-year-old students.

Explain recursion using a fun story. Use very simple language, include one everyday example, and keep the explanation under 150 words. Avoid technical terms unless you explain them.
```

### Final LLM Output (V3)

Imagine you have a set of Russian nesting dolls. When you open the biggest doll, there is a smaller doll inside. Inside that doll is another smaller doll, and so on.

Recursion is a bit like that. It happens when something repeats the same action again and again, but each time on a smaller version of itself.

For example, imagine asking a friend to open a doll, and inside each doll they find another doll to open. The process continues until there are no more dolls left.

Once the smallest doll is reached, the process stops. That stopping point is what makes recursion work instead of repeating forever.

---

## 1.1 Scenario B: Professional Email

### Goal

Draft an email declining a job offer politely while expressing continued interest in the company.

### Initial Prompt (V1)

```text
Write an email rejecting a job offer.
```

### LLM Output (V1)

Dear Hiring Manager,

Thank you for the offer. I have decided not to accept the position.

Sincerely,
[Name]

### Issues with Output

* Too brief and impersonal.
* Does not express appreciation.
* Does not maintain a professional relationship.
* Gives no reason for declining.

### Refined Prompt (V2)

```text
Write a professional email declining a job offer.

The email should:
- thank the company
- explain that I accepted another opportunity
- remain respectful and professional
- express interest in future opportunities
```

### LLM Output (V2)

Dear Hiring Manager,

Thank you for offering me the position. I appreciate the time and effort invested throughout the hiring process.

After careful consideration, I have accepted another opportunity that aligns with my current goals. I was impressed by your organization and hope our paths cross again in the future.

Best regards,
Ravi Kumar Roy

### Issues with Output

* Professional and clear.
* Could sound warmer.
* Could better acknowledge the company culture and interview experience.

### Final Prompt (V3)

```text
You are a professional career advisor.

Write a warm and professional email declining a job offer because I accepted a research internship that aligns with my long-term goals.

Include:
- gratitude for the opportunity
- appreciation for the interview experience
- positive comments about the company culture
- interest in future opportunities

Tone: respectful, genuine, and professional.
```

### Final LLM Output (V3)

Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you sincerely for offering me the opportunity to join your team. I greatly appreciate the time and effort invested throughout the interview process and enjoyed learning more about the work your organization is doing.

After careful consideration, I have decided to accept a research internship that aligns closely with my long-term academic and career goals. This decision was not easy because I was genuinely impressed by your company's collaborative culture and the professionalism of everyone I met.

I am grateful for your confidence in me and hope to stay connected for possible opportunities in the future.

Thank you again for your understanding, and I wish you and your team continued success.

Best regards,

Ravi Kumar Roy

---

## 1.1 Scenario C: Creative Content

### Goal

Generate a creative marketing tagline for a new eco-friendly water bottle brand called **EcoSip**.

### Initial Prompt (V1)

```text
Create a tagline for an eco-friendly water bottle.
```

### LLM Output (V1)

Drink Green.

### Issues with Output

* Too generic.
* Not memorable.
* Does not establish a brand identity.
* Lacks creativity.

### Refined Prompt (V2)

```text
You are a marketing copywriter.

Create 5 catchy taglines for an eco-friendly water bottle brand aimed at environmentally conscious university students.
```

### LLM Output (V2)

1. Sip Smart, Live Green
2. Every Refill Counts
3. Better Hydration, Better Planet
4. Reuse Today, Protect Tomorrow
5. Hydrate with Purpose

### Issues with Output

* More creative than V1.
* Some slogans feel common.
* Could create stronger emotional appeal and brand recognition.

### Final Prompt (V3)

```text
You are an award-winning branding consultant.

Generate 10 modern taglines for a sustainable water bottle brand called EcoSip.

Requirements:
- Target audience: Gen Z and university students
- Emphasize sustainability and healthy living
- Keep each tagline under 8 words
- Make them memorable and brandable
```

### Final LLM Output (V3)

1. EcoSip. Small Bottle, Big Impact.
2. Refill Today. Restore Tomorrow.
3. Drink Clean. Live Green.
4. Hydration Without the Waste.
5. Every Sip Supports Change.
6. Carry Water, Not Plastic Waste.
7. Refill the Bottle, Not Landfills.
8. Sustainable by Nature.
9. Better Choices Start with a Sip.
10. EcoSip Your Way Forward.

---

## 1.2 Iteration Documentation

### Scenario A: Technical Explanation

| Version | Prompt                                                         | What Changed                                        | Why This Improved the Output                            |
| ------- | -------------------------------------------------------------- | --------------------------------------------------- | ------------------------------------------------------- |
| V1      | Explain recursion.                                             | N/A                                                 | N/A                                                     |
| V2      | Added role assignment and audience information.                | Introduced simple language and a real-life example. | Made the explanation easier for children to understand. |
| V3      | Added storytelling, tone requirements, and length constraints. | Included a structured learning approach.            | Produced a more engaging and memorable explanation.     |

### Scenario B: Professional Email

| Version | Prompt                                                                  | What Changed                              | Why This Improved the Output                              |
| ------- | ----------------------------------------------------------------------- | ----------------------------------------- | --------------------------------------------------------- |
| V1      | Write an email rejecting a job offer.                                   | N/A                                       | N/A                                                       |
| V2      | Added professionalism and relationship-building requirements.           | Included gratitude and future networking. | Improved professionalism and tone.                        |
| V3      | Added role assignment and specific context about a research internship. | Introduced warmth and personalization.    | Produced a more authentic and relationship-focused email. |

### Scenario C: Creative Content

| Version | Prompt                                                        | What Changed                           | Why This Improved the Output                             |
| ------- | ------------------------------------------------------------- | -------------------------------------- | -------------------------------------------------------- |
| V1      | Create a tagline for an eco-friendly water bottle.            | N/A                                    | N/A                                                      |
| V2      | Added role assignment and target audience.                    | Requested multiple taglines.           | Increased creativity and relevance.                      |
| V3      | Added branding objectives, audience details, and constraints. | Specified tone and style expectations. | Generated stronger and more memorable marketing slogans. |

---

## 1.3 Role and Context Analysis

Role assignment significantly improved the quality of the responses. When I assigned the model the role of a creative teacher, it generated explanations that were more engaging and appropriate for children. Similarly, assigning the role of a professional career advisor resulted in a more polished and relationship-oriented email.

Context setting also improved the relevance of the outputs. By specifying the target audience, purpose, and tone, the model was able to tailor its responses more effectively. The final outputs felt more focused and aligned with the intended goals than the initial generic responses.

Overall, I observed that role and context prompting reduced ambiguity and helped the model generate content that better matched user expectations.
