# FileSenseAI

FileSenseAI is an an AI-powered file organizer that reads every file in a folder you choose, understands what each one is actually about using AI embeddings, groups them into topic clusters, has an AI name each topic, and reorganizes the folder so you end up with zero loose files, just a clean set of sensibly named topic folders. It runs as a local web app, opening automatically in your browser

<p align="center">
  <img src="images/image1.png" alt="FileSenseAI folder browser" width="49%" />
  &nbsp;
  <img src="images/image2.png" alt="FileSenseAI results" width="49%" />
</p>

## Key Features

- **Understands File Content**: Uses Apache Tika to extract real text from PDFs, Word documents, and plain text files, then Cohere's embedding model to understand what each file is actually about
- **Automatic Topic Clustering**: Groups files by genuine semantic similarity using K-means clustering
- **AI-Named Folders, With a Smart Fallback**: An LLM names each cluster based on its real content. If that call ever fails, the fallback name is built from the cluster's actual file names instead of a generic bucket
- **Safe File Moves**: Automatically renames on collision rather than overwriting if two files would land in the same folder with the same name

## Technologies Used

- **Java 17**
- **Spring Boot**
- **Apache Tika**: Extracts real text content from PDFs, Word documents, and other file formats
- **LangChain4j**: Provides the document splitting utility used to extract representative excerpts from each file before embedding
- **Cohere**: The embedding model that turns file content into a vector, and the language model that names each topic cluster
- **Smile**: Java's machine learning library, used for K-means clustering of the embedding vectors

## How Files Get Sorted

1. You pick a folder in the browser UI
2. Every file in that folder gets its text extracted with Apache Tika, in parallel across multiple threads
3. Each file's text gets embedded by Cohere into a vector, built from excerpts taken from the start, middle, and end of the file for a more representative signal
4. Smile's K-means clustering groups those vectors into topic clusters
5. For each cluster, Cohere is asked to suggest a short folder name based on real file names and content samples, run in parallel across several clusters at once
6. The tool creates those folders and moves every file into its match
7. You're left with zero loose files, and a clear "Done" screen showing exactly what went where

## Prerequisites

- JDK 17
- Maven 3.9 or later
- A free Cohere API key from `https://dashboard.cohere.com/api-keys`

## Installation

**Clone the repository:**
```bash
git clone https://github.com/MrZuberi/FileSenseAI.git
cd FileSenseAI
```

**Set your Cohere API key:**
```bash
# macOS / Linux
export COHERE_API_KEY="your-api-key-here"

# Windows (PowerShell)
$env:COHERE_API_KEY="your-api-key-here"
```

**Build:**
```bash
mvn clean package
```

**Run:**
```bash
mvn spring-boot:run
```

A browser tab opens automatically at `http://localhost:8080`

## Usage

1. The browser UI opens showing your home folder, click into subfolders to navigate
2. Once you're in the folder you want organized, click "Organize This Folder"
3. A "Done" screen shows every folder created and how many files landed in each

## License

MIT License.
