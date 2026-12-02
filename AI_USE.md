# AI Use

## Platforms used
- Claude (by Anthropic): to turn the flowchart into Python code, fix errors, check my results, write the Lovable prompt, and help with the README, reflection and GitHub steps.
- Lovable: to build the live web app from a written prompt.

## Prompts, in order

### Claude


1. "elif amount <= 1000: this part shows invalid syntax"
   Changed: Explained common causes of elif errors.

2. [Pasted my code] "what is wrong with my code"
   Changed: Found my inconsistent indentation and gave a corrected version.

3. [Screenshot of IndentationError] "what should i do"
   Changed: Pointed out the extra space before else: and how to remove it.

4. [Screenshot of AttributeError] "what do i do here"
   Changed: Found my typo (.low() instead of .lower()) and the stray "Ö".

5. [Screenshot of my output] "is this correct"
   Changed: Confirmed my output was correct and suggested more test cases.

6. [Pasted my final code] "give me vibe code instructions to display it in lovable"
   Changed: Produced the prompt I used in Lovable.

7. [Uploaded 3 app screenshots] "are these fine enough to submit as my lovable screenshots for my work"
   Changed: Confirmed they were correct and suggested extra test cases.

8. [Screenshot of GitHub upload page] "where is live app"
    Changed: Explained the link comes from Lovable's Publish button, and that screenshots must go in a screenshots/ folder.

9. [Screenshot of GitHub new file page] "what layout are talking about and where is the ## live ap"
    Changed: Showed me to edit the existing README.md and where the link goes.

10. "how do i do the table"
    Changed: Explained Markdown table syntax and gave my test table.

11. [Screenshots of my README] "is this fine"
    Changed: Pointed out heading, spacing and typo fixes.

12. "how do i do the ai use part where do i go"
    Changed: Gave me the steps to create AI_USE.md and a first version of it.

13. [Screenshot of GitHub commit pop-up] "what do i do nhere"
    Changed: Told me to click the green Commit changes button.

14. [Screenshot of my saved README] "where do i go to satrt the ai thing"
    Changed: Showed me how to open Create new file, and reminded me to upload main.py, plan.png and the screenshots folder.

### Lovable

15. The full prompt written by Claude in step 7 (Mobile Money Fee Calculator with Amount input, Yes/No toggle, Calculate and Reset buttons, GH₵ result card, green design).
    Changed: Generated the first version of my working app.

