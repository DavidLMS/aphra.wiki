Incorporating 🌐💬 Aphra into your pipeline allows you to automate the translation of content whenever specific triggers occur, such as a push to a repository. While this page specifically demonstrates how to set up such a pipeline using GitHub Actions, the same principles can be applied to other CI/CD tools or workflows.

## Step 1: Set Up Aphra in Your Project

To begin, you'll need to include the necessary components of Aphra in your project.

1. **Copy the Aphra folder**: Start by copying the `aphra` folder from the [Aphra repository](https://github.com/DavidLMS/aphra) into your own project. This folder contains all the necessary scripts and configurations.
   
2. **Modify the prompts**: Customize the prompts in the `prompts` folder to better suit your content. Most importantly, adapt the `step5_user.txt` prompt to guide the translation process according to your specific needs. You can see an example of how this was done for a blog in [this file](https://github.com/DavidLMS/davidlms.com/blob/master/aphra/prompts/step5_user.txt).

3. **Include aphra_runner.py**: Copy the `aphra_runner.py` script to the root of your project. This script allows you to execute Aphra from the command line, which is essential for running it within a GitHub Action.

4. **Add your API key as a secret**: In the case of GitHub Actions, it's important to store your API key securely by adding it as a secret in your repository settings. In this example, the secret is named `API_KEY_OPENROUTER`. This ensures that your API key is not exposed in plaintext within your repository.

## Step 2: Set Up the GitHub Action

Next, you'll set up a GitHub Action to automate the translation process whenever content is pushed to your repository.

### Example GitHub Action

Here is an example of a GitHub Action that translates new or modified blog posts from Spanish to English:

```yaml
name: Translate New and Modified Posts

on:
  push:
    paths:
      - 'site/content/es/posts/**'

jobs:
  translate:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout repository
      uses: actions/checkout@v3
      with:
        fetch-depth: 2

    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.9'

    - name: Install dependencies
      run: |
        pip install -r aphra/requirements.txt

    - name: Create config.toml
      run: |
        echo '[openrouter]' > aphra/config.toml
        echo 'api_key = "${{ secrets.API_KEY_OPENROUTER }}"' >> aphra/config.toml
        echo '' >> aphra/config.toml
        echo '[llms]' >> aphra/config.toml
        echo 'writer = "anthropic/claude-3.5-sonnet:beta"' >> aphra/config.toml
        echo 'searcher = "perplexity/llama-3-sonar-large-32k-online"' >> aphra/config.toml
        echo 'critiquer = "anthropic/claude-3.5-sonnet:beta"' >> aphra/config.toml

    - name: Identify new or modified posts
      id: changes
      run: |
        git diff --name-only --diff-filter=AMR HEAD^ HEAD | tr -d '"' | grep "^site/content/es/posts/" | grep "index.md$" | perl -pe 's/\\([0-3][0-7]{2})/chr(oct($1))/ge' > modified_files.txt || true
        if [ -s modified_files.txt ]; then echo "changes_detected=true" >> $GITHUB_OUTPUT; else echo "changes_detected=false" >> $GITHUB_OUTPUT; fi

    - name: Translate posts
      if: steps.changes.outputs.changes_detected == 'true'
      run: |
        while IFS= read -r file; do
          # Extract the folder name (post name)
          folder=$(dirname "$file")
          folder_name=$(basename "$folder")
          post_name=$(basename "$folder_name")

          # Create the target directory if it doesn't exist
          mkdir -p "site/content/en/posts/$post_name"

          # Copy the files from the source directory to the target directory
          cp "$folder"/* "site/content/en/posts/$post_name/"

          # Translate the index.md file
          python aphra_runner.py aphra/config.toml Spanish English "$folder/index.md" "site/content/en/posts/$folder_name/index.md"
        done < modified_files.txt

    - name: Commit changes
      if: steps.changes.outputs.changes_detected == 'true'
      run: |
        git config --global user.name "github-actions[bot]"
        git config --global user.email "41898282+github-actions[bot]@users.noreply.github.com"
        git add site/content/en/posts/
        git commit -m "Translated new/modified posts using Aphra"
        git push
```

### Explanation of the GitHub Action

- **Checkout repository**: This step checks out the latest version of your repository, ensuring the Action has access to all necessary files.
  
- **Set up Python**: Sets up the Python environment needed to run Aphra.

- **Install dependencies**: Installs the dependencies required by Aphra using the `requirements.txt` file.

- **Create config.toml**: Generates the `config.toml` file needed by Aphra, inserting your API key and configuring the language models.

- **Identify new or modified posts**: This step identifies any new or modified Markdown files (e.g., `index.md`) in your content directory. If changes are detected, it saves the list of files for the next step.

- **Translate posts**: For each modified post, this step creates a corresponding directory in the target language's content directory (e.g., `site/content/en/posts/`). It then runs the `aphra_runner.py` script to translate the post and save the result in the target directory.

- **Commit changes**: If any translations were performed, this step commits the changes back to the repository.

## Customization

You can adapt the above GitHub Action to fit your specific needs by:

- Changing the source and target languages.
- Modifying the paths to suit your project structure.
- Adjusting the commands in the `aphra_runner.py` script as needed.

By following these steps, you can integrate 🌐💬 Aphra into your GitHub Actions pipeline to automatically translate content whenever changes are made to your repository. This ensures your content is always available in multiple languages, helping you reach a broader audience.