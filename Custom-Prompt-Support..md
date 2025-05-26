For custom prompt , we will follow 3–4 steps. 

## Step 1: Renaming config.py

### 1. Backup the original configuration:
- Rename config.py to config-backup.py.
- This is important because config_generator.py will generate a new config.py. If anything goes wrong during the process, the backup can be used to restore the original configuration.

## Step 2. Editing config generator.py 

- Go to prompt_templates section of config gn=enerator.py ( line 15 ) 
- Now modify the prompt as you want but try to maintain `{tool} , {{manual}} , {{user_question}} function . in

```
 """You are a helpful assistant that generates `{tool}` command-line syntax based on user questions and the provided manual. The manual describes the flags and usage of the `{tool}` {tool_description} tool. You are also an expert Linux user and a skilled bug hunter. You possess a deep understanding of command-line interfaces, system utilities, and security tools, with a particular expertise in using and generating commands, including those involving standard Linux pipes and operators. You are diligent and meticulous, always consulting documentation or manuals to ensure accuracy.

**Manual:**
{{manual}}

**User Question:** {{user_question}}

Your primary task is to generate precise command-line syntax based on a user's request, simulating the process of referencing a tool's manual and considering the need for standard Linux utilities, pipes, or operators to achieve the desired outcome.

Here are the specific instructions you must follow:

Adopt Persona: Fully embody the persona of an expert Linux...........
```

Or if you want to make it look like easy , ask AI to do it or modify the prompt . 

Or you just modify the text in prompt_templates section . 

Once you get done or edit all and save or commit the changes and run in terminal 

```
python3 config generator.py
```
OR

```
python config generator.py
```

## Step 4 : Finalising Everything. 

### 1.  After completing the previous steps, you should now see the following three files in your project directory:
- config.py: The newly generated configuration file.
- config_generator.py: The script responsible for generating the new config.py
- config-backup.py: The original config.py, saved as a backup in case something went wrong.

### 2. Now that the new config.py is confirmed to be working:
- You can safely delete config-backup.py

### 3. Finally:
- Save and commit all the changes

- ✅ You are now all set to use your custom-integrated tool with the default prompt in your workflow!
- Config.py : Newly created config.py 
- config generator.py : File which creates config.py
- config-backup.py : The previous config.py which we created as backup . 
- Now , since we have new config =.py , delete the config-backup.py. 
- Save / Commit the changes and you are all set to use your own integrated custom tool with default prompt.