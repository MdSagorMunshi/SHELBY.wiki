# Shelby Wiki

## Introduction

Welcome to the Shelby Wiki! This documentation provides information about the Shelby command-line utility, its features, and how to use them.

## Table of Contents

1. [Key Features](#key-features)
2. [Getting Started](#getting-started)
   - [Clone the Repository](#clone-the-repository)
   - [Install Dependencies](#install-dependencies)
   - [Run the Tool](#run-the-tool)
   - [Follow On-Screen Prompts](#follow-on-screen-prompts)
3. [Dependencies](#dependencies)
4. [Author](#author)
5. [Feedback](#feedback)

## Key Features

- **HTTP Status Code Checker**: Verify the status code of a URL with ease.
- **Password Generator**: Create strong and secure passwords effortlessly.
- **File Encryption/Decryption**: Encrypt and decrypt files for added security.
- **Network Information Tool**: Retrieve detailed information about your network.
- **GitHub Repository Analyzer**: Analyze GitHub repositories for key metrics and details.
- **System Resource Monitor**: Keep track of CPU, memory, and disk usage.
- **Random IP Generator**: Generate random IPv4 addresses on the fly.
- **Random Proxy Generator**: Create random IPv4 proxy addresses for your applications.
- **Random UserAgent Generator**: Generate diverse user-agent strings for web scraping.
- **URL Shortener**: Shorten URLs using the Bitly API.
- **Rickroll**: Because every tool needs a touch of humor!

## Getting Started

### Usage

1. Clone the repository:

    ```bash
    git clone https://github.com/MdSagorMunshi/Shelby.git
    ```

2. Install dependencies:

    ```bash
    pip install -r requirements.txt
    ```

3. Run the tool:

    ```bash
    python shelby.py
    ```

4. Follow the on-screen prompts to select and use the desired tool.

## Dependencies

- colorama==0.4.4
- cryptography==3.4.7
- fake-useragent==0.1.11
- Faker==9.1.4
- github==1.2.7
- psutil==5.8.0
- requests==2.26.0

## Note

- Make sure to replace `YOUR_BITLY_ACCESS_TOKEN` with your actual Bitly access token in the `shorten_url` function.

## Author

- **Ryan Shelby**

## Feedback

Your feedback is valuable! If you encounter issues, have suggestions, or want to contribute, please open an issue or submit a pull request.

