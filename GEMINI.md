# GEMINI.md

## Project Overview

This project contains custom FreeSWITCH modules that provide speech recognition (ASR) and text-to-speech (TTS) functionality. It is a dependency for the `easycallcenter365` intelligent telephone customer service system.

The main components are:

*   **`mod_funasr`:** A FreeSWITCH module that integrates with the FunASR engine for speech recognition.
*   **`mod_aliyun_tts`:** A FreeSWITCH module that integrates with the Alibaba Cloud TTS service for speech synthesis.
*   **`libhv`:** A high-performance, cross-platform event loop library used by the custom modules to handle network I/O.
*   **FreeSWITCH Configuration:** A set of configuration files for FreeSWITCH, including module loading, dialplan, and ASR/TTS settings.
*   **Database Schema:** A SQL script to set up the MySQL database used by FreeSWITCH.

## Building and Running

The project can be built from source on Debian 12 or run using a pre-compiled Docker image.

### Building from Source

The following steps summarize the build process described in `docs/zh-cn/FreeSWITCH-install-docs.md`:

1.  **Download FreeSWITCH:** Download and extract the FreeSWITCH source code.
2.  **Merge Code:** Copy the `src` and `libs` directories from this project into the FreeSWITCH source tree.
3.  **Install Dependencies:** Install the required build tools and libraries, including `cmake`, `g++`, and the FreeSWITCH build dependencies.
4.  **Compile `libhv`:** Compile and install the `libhv` library.
5.  **Compile `rapidjson`:** Compile and install the `rapidjson` library.
6.  **Compile Modules:** Compile `mod_funasr` and `mod_aliyun_tts` using the provided `g++` commands.
7.  **Configure FreeSWITCH:** Copy the configuration files from `FreeSWITCH-Config-Files` to the FreeSWITCH installation directory.
8.  **Set up Database:** Create a MySQL database and import the schema from `sql/freeswitch-1.10.11.sql`.
9.  **Start FreeSWITCH:** Start the FreeSWITCH server.

### Running with Docker

A pre-compiled Docker image is available for easier setup. The image includes FreeSWITCH with the custom modules already installed. See the `README.md` for the download link and setup instructions.

## Development Conventions

*   **Code Style:** The C++ code for the modules should follow the existing style.
*   **Libraries:** The project uses `libhv` for event-driven programming.
*   **Configuration:** FreeSWITCH configuration is managed through XML files.
*   **Database:** The project uses a MySQL database for data storage.
