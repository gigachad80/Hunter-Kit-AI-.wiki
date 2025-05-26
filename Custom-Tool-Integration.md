For custom tool integration, we will follow 3–4 steps. As a demo, we will use the TLSX tool developed by the PD Team.
 
## Step 1 : ( Editing Manuals )

- Navigate to the manuals directory and create a file named tlsx_manual.txt (or tool-name_manual.txt for other tools). 
- Visit the tool’s GitHub or GitLab repository and copy the help/usage section.

Alternatively, if there is no usage section in the repository:

- Install the tool locally and run tlsx -h (or tool-name -h) to display the help information.
- Copy the output and paste it into the tool-name_manual.txt file. 

![image](https://github.com/user-attachments/assets/e470a228-3518-48f6-b584-1b1e62c1dde3)

- Commit / Save  the changes . 

## Step 2 : ( Editing Hunter-Kit-AI.py )

- Navigate to the manuals section of the hunter_kit_ai.py file (line 25).
- Add the new tool in the following format:
```
'tool_name': load_manual('tool-name_manual.txt'),
```
- For this example, add:
```
'tlsx': load_manual('tlsx_manual.txt'),
```
- ⚠️ Note: Make sure to insert the entry alphabetically within the section to keep it organized and maintainable.

### Update the tool classification. 

- Scroll down to the Tool Classification section (line 457).
- Add your tool to the appropriate category. For instance, since tlsx is a reconnaissance tool, include it as shown below:
```
"Reconnaissance": ["subfinder", "amass", "dnsx", "shuffledns", "puredns", "tlsx"]
```
- Again, ensure the tool is placed in alphabetical order within its category list.




