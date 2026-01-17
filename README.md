# Resume Critiquer

A Streamlit application that uses AI (powered by OpenAI's GPT-4) to provide constructive feedback on resumes. Upload your resume as a PDF or TXT file and get expert-level analysis to improve your job applications.

## Features

- **Resume Upload**: Support for PDF and TXT formats.
- **AI Analysis**: Detailed feedback on content clarity, skills presentation, experience descriptions, and more.
- **Job-Specific Advice**: Optionally specify a target job role for tailored recommendations.
- **Easy-to-Use Interface**: Built with Streamlit for a smooth user experience.

## Installation

1. Clone the repository:
   ```
   git clone https://github.com/mshakti/resume-critiquer.git
   cd resume-critiquer
   ```

2. Install the package and dependencies:
   ```
   pip install -e .
   ```

3. Set up your environment:
   - Create a `.env` file in the root directory.
   - Add your OpenAI API key:
     ```
     OPENAI_API_KEY=your_api_key_here
     ```

## Usage

Run the Streamlit app:
```
streamlit run main.py
```

Upload your resume, enter a job role if desired, and click "Analyze Resume" to receive AI-generated feedback.

## Requirements

- Python 3.8 or higher
- OpenAI API key

## Dependencies

- openai
- pypdf2
- python-dotenv
- streamlit

## License

This project is open-source. Feel free to use and modify it.