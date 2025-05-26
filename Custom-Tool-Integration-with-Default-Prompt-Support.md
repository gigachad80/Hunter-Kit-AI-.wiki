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
- Commit / Save  the changes . 

## Step 3 : ( Editing Config Generator.py ) 

### 1. Backup the original configuration:
- Rename config.py to config-backup.py.
- This is important because config_generator.py will generate a new config.py. If anything goes wrong during the process, the backup can be used to restore the original configuration.

### 2. Add the tool to the tool_descriptions section:
- Go to line 4 in config_generator.py to locate the tool_descriptions dictionary.
- Add your tool and its description in the following format:
- Example ( before ) : 

```
tool_descriptions = {
    'subfinder': 'subdomain enumeration',
    'naabu': 'port scanning',
    'tool-name': 'description',
}
```
- Example ( After ) : 

```
tool_descriptions = {
    'subfinder': 'subdomain enumeration',
    'naabu': 'port scanning',
    'tlsx': 'fast and configurable TLS grabber focused on TLS-based data collection.',
}
```
- Commit / Save  the changes . 

- ✅ Note:
- Keep the description as short and concise as possible.
- Ensure that each entry ends with a comma, except the last one in the dictionary.
- If the script throws a syntax error, it could be due to a trailing comma after the last item. For example:
```
'xsstrike': 'XSS testing'
}
```

- Save/ Commit all changes 
## Step 4 : Finalising Everything. 

### 1. Now run the config generator.py 

```
python3 config generator.py
```
OR

```
python config generator.py
```


### 2.  After completing the previous steps, you should now see the following three files in your project directory:
- config.py: The newly generated configuration file.
- config_generator.py: The script responsible for generating the new config.py
- config-backup.py: The original config.py, saved as a backup in case something went wrong.

### 3. Now that the new config.py is confirmed to be working:
- You can safely delete config-backup.py

### 4. Finally:
- Save and commit all the changes

- ✅ You are now all set to use your custom-integrated tool with the default prompt in your workflow!
- Config.py : Newly created config.py 
- config generator.py : File which creates config.py
- config-backup.py : The previous config.py which we created as backup . 
- Now , since we have new config =.py , delete the config-backup.py. 
- Save / Commit the changes and you are all set to use your own integrated custom tool with default prompt. 

