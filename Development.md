# Use of GitHub Codespaces and GitPod

The configuration for using VS Code within GitHub Codespaces and GitPod is already provided.  
To use this, simply click on one of the following buttons to start the corresponding environment:  
[![Open in GitHub Codespaces](https://img.shields.io/badge/Open_in_GitHub_Codespaces-blue?logo=github)](https://codespaces.new/scrabscrap/scrabble-scraper-v2?quickstart=1)  
[![Open in GitPod](https://img.shields.io/badge/Open_in_Gitpod-blue?logo=gitpod)](https://gitpod.io/#https://github.com/scrabscrap/scrabble-scraper-v2)


# Setting up a development system on macOS

1. Install the necessary tools via [Homebrew](https://brew.sh/index_de):

    ```bash
    brew install git
    brew install node
    brew install python@3.11
    brew install visual-studio-code --cask
    ```

2. Set up Git identifiers (optional):

    ```bash
    git config --global user.name "Your Name"
    git config --global user.email "your.email@example.com"
    ```

3. Clone the repository:

    ```bash
    cd <destination-folder>
    git clone https://github.com/scrabscrap/scrabble-scraper-v2.git
    ```

4. Set up the Python virtual environment:

    ```bash
    cd ~/scrabble-scraper-v2/python
    python3 -m venv .venv --prompt cv
    source .venv/bin/activate
    ```

5. Install required Python libraries:

    ```bash
    cd scrabble-scraper-v2/python
    source .venv/bin/activate
    pip install -U pip setuptools wheel
    pip install -U -r requirements.txt
    ```

> [!Note]
> Libraries that are not compatible with macOS have been omitted from `requirements.txt`.

6. Open the project in VS Code using the workspace file `scrabble-scraper-v2.code-workspace`.  
   In VS Code, select the Python interpreter ('cv', venv).

   This provides the following workspace folders:
   
   - Python  
   - Web-App  
   - Documentation  
   - Scripts  


## Accessing the Raspberry Pi via SSH key

Local Computer

```bash
cd ~/.ssh
# Create the scrabscrap SSH key
ssh-keygen -f ~/.ssh/scrabscrap -t ecdsa
# Copy the key to the Raspberry Pi (replace user@host accordingly)
ssh-copy-id -i ~/.ssh/scrabscrap user@host
```

To configure a different SSH key for the host scrabscrap, edit the SSH config:

```bash
nano ~/.ssh/config
```

Add the following entries:

```text
Host scrabscrap
  HostName scrabscrap
  User <username>
  IdentityFile ~/.ssh/scrabscrap
```

## Recommended VS Code Extensions

Essential Extensions:
* GitGraph (mhutchie)
* Better Git Line Blame (Mitchell Kember)
* Markdown Preview Enhanced (Yiyi Wang)
* Python (Microsoft)
* Pylance (Microsoft)
* Python Debugger (Microsoft)
* Ruff (Astral Software)

Optional Extensions:
* GitHub Codespaces
* GitHub Copilot

For Remote Development on Raspberry Pi:
* Remote SSH (Microsoft)
* Remote SSH: Editing Configuration Files (Microsoft)

> [!Note]
> Remote access consumes a lot of memory.

After starting the SSH connection, open the workspace `~/scrabble-scraper-v2/scrabble-scraper-v2.code-workspace`.


## Linting and Formatting

Currently, RUFF is used for linting and formatting.

Configuration:

```toml
[tool.ruff]
line-length = 128
src = ["src", "test", "simulator", "ignore"]

[tool.ruff.format]
quote-style = "single"
skip-magic-trailing-comma = true

[tool.ruff.lint]
select = ["E", "F", "B", "B9", "C4", "PYI"]
ignore = ["RUF012"]

[tool.ruff.lint.flake8-annotations]
suppress-dummy-args = true

[tool.ruff.lint.isort]
combine-as-imports = true
split-on-trailing-comma = false
```

> [!Note]
> There are workflows configured on GitHub to perform checks using:
> *	flake8
> *	pylint
> * mypy
> * coverage

## Setting .alias

It is advisable to create the following alias entries:

```bash
alias ll='ls -al'
alias ..='cd ..'
alias ...='cd ../..'
alias workon='f(){ source ~/.venv/$1/bin/activate; }; f'
```

## Setting .zshrc

To execute Python code in VS Code RUN mode, add the following line to .zshrc:

```bash
export PYTHONPATH=src:$PYTHONPATH
```

# Generating Documentation

To generate documentation as PDF files, install:

* pandoc
* texlive

> [!Note]
> When using GitHub Codespaces or GitPod, these packages are pre-installed.

Run the script `make_pdf.sh` in the docs directory. The generated documents will be saved in a pdf folder.

# Running the Python Application

## On Raspberry Pi

Before starting, copy the default configuration files:

```bash
cp defaults/{scrabble.ini,log.conf,ftp-secret.ini} python/work/
```

Activate the virtual environment (cv) and start the app:

```bash
cd scripts
python src/scrabscrap.py
```

The API will be available at:
* http://localhost:5050
* If localhost doesn’t work, try http://127.0.0.1:5050 or the computer’s IPv4 address.

Alternatively, start the app using:

```bash
scripts/scrabscrap.sh
```

> [!Note]
> ScrabScrap runs as a background process.


## On macOS / GitHub Codespaces / GitPod

Since Raspberry Pi hardware is not available, a simulation is required.

Copy the default configuration files:

```bash
cp defaults/{scrabble.ini,log.conf,ftp-secret.ini} python/work/
```

If using GitHub Codespaces or GitPod, this step is automated.

Start the simulator:

```bash
cd python
python simulator/simulator.py
```

Access the simulated application at:

* `http://localhost:5050/simulator`

# Running Tests & Performance Analysis

Test Code Coverage

```bash
cd python
./qa.sh -c coverage
```

Performance Analysis (Example)

```bash
cd python
cp -n defaults/* work/
python -m cProfile -o test_scrabble_game.prof test/test_scrabble_game.py
```

To visualize results:

```bash
snakeviz test_scrabble_game.prof
```

# Running the Web Application

To link Python application data to the web app, create a symbolic link:

```bash
cd react/public
ln -s ../../python/work/web web
```

> [!Note]
> This step is automated in GitHub Codespaces and GitPod.

Initialize dependencies:

```bash
cd react
npm install
```

Start the web application:

```bash
cd react
npm start
```

Open in a browser:
* `http://localhost:5173`
