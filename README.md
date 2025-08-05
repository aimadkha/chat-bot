
# Flutter Chat Bot (Llama GPT)

This project is a cross-platform chat bot application built with Flutter. It provides a simple chat interface that allows users to interact with an AI assistant powered by a Llama-based language model via an HTTP API.

## Features

- **User Authentication:** Simple login page for user access.
- **Chat Interface:** Real-time chat with an AI assistant.
- **Llama Model Integration:** Connects to a Llama-based backend (customizable API endpoint).
- **Cross-Platform:** Runs on Android, iOS, Web, Linux, macOS, and Windows.

## Screenshots
![Login Page](images/enset.png)

## Getting Started

### Prerequisites
- [Flutter SDK](https://flutter.dev/docs/get-started/install)
- Dart SDK (comes with Flutter)
- A running Llama-based API backend (see below)

### Installation
1. Clone this repository:
   ```zsh
   git clone https://github.com/mohamedYoussfi/flutter-chat-bot-LIamma-GPT.git
   cd flutter-chat-bot-LIamma-GPT
   ```
2. Install dependencies:
   ```zsh
   flutter pub get
   ```
3. Run the app:
   ```zsh
   flutter run
   ```

### Configuration
- The chat bot connects to a Llama-based API endpoint. Update the API URL in `lib/pages/chabot.page.dart` if needed:
  ```dart
  Uri uri = Uri.parse("http://<YOUR_API_HOST>:11434/v1/chat/completions");
  ```

## Project Structure
- `lib/main.dart`: App entry point and routing.
- `lib/pages/login.page.dart`: Login UI.
- `lib/pages/chabot.page.dart`: Chat interface and API integration.
- `images/`: App images and assets.

## Backend API
This app expects a Llama-based chat completion API compatible with OpenAI's chat API format. You can use [Ollama](https://ollama.com/) or any similar service.

## License
This project is for educational purposes.
