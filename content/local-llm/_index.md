
# Getting Started With Ollama

This guide will walk you through connecting to our shared Ollama server. Because the server is hosted securely on a Tailscale private network (tailnet), you will need to install Tailscale and configure your local environment to route requests to the remote machine instead of your own computer.

---

## 1. Download and Configure Tailscale

To access the server, you first need to securely join our Tailscale network.

1.  **Download Tailscale:** Go to the [Tailscale Download Page](https://tailscale.com/download) and install the application for your operating system (Windows, macOS, or Linux).
2.  **Log In / Authenticate:** Open the Tailscale application and log in.
    *   *Note: If you were given a specific Tailscale Auth Key by the network admin, you can join via the command line: `tailscale up --authkey <YOUR_AUTH_KEY>`*
3.  **Get the Server IP:** Once connected to the network, you will be able to see the shared Ollama machine in your Tailscale dashboard or client menu. Note the **Tailscale IP address** of the Ollama server (it usually starts with `100.x.x.x`).

---

## 2. Download the Ollama CLI

Even though the models are running on a remote server, downloading the local Ollama app gives you access to the highly convenient command-line interface (CLI) to interact with the server.

1.  Go to the [Ollama Download Page](https://ollama.com/download).
2.  Install the version for your local operating system.
3.  You do **not** need to keep the local Ollama background app running. You only need the CLI tool installed.

---

## 3. Directing Ollama to the Remote Machine

By default, the Ollama CLI tries to communicate with `localhost`. You need to tell it to talk to the shared Tailscale machine instead by setting the `OLLAMA_HOST` environment variable.

### For macOS and Linux:
Open your terminal and run:
```bash
export OLLAMA_HOST="http://<TAILSCALE_SERVER_IP>:11434"
```
*(To make this permanent, add the line above to your `~/.bashrc` or `~/.zshrc` file).*

### For Windows (Command Prompt):
```cmd
set OLLAMA_HOST=http://<TAILSCALE_SERVER_IP>:11434
```

### For Windows (PowerShell):
```powershell
$env:OLLAMA_HOST="http://<TAILSCALE_SERVER_IP>:11434"
```

> **Troubleshooting Note:** If you cannot connect, the server administrator may need to ensure the remote Ollama instance is configured to listen on all network interfaces by setting `OLLAMA_HOST=0.0.0.0` on the host machine.

---

## 4. Using the Model in the Terminal

Once your environment variable is set, using the remote server feels exactly like using it locally. All computation happens on the shared machine.

To chat with a model (e.g., `MedAIBase/MedGemma1.5:4b`), simply type:
```bash
ollama run MedAIBase/MedGemma1.5:4b
```

### Helpful Commands:
*   `ollama list` - View all models currently downloaded on the shared server.
*   `ollama pull <model_name>` - Download a new model to the shared server. (Please coordinate with the group before downloading massive models!)
*   `ollama rm <model_name>` - Delete a model from the shared server.

---

## 5. Using the Model in a TypeScript Application

If you are building applications that need to interface with the shared Ollama server, you can use the official Ollama JavaScript/TypeScript library.

### Installation
First, install the package in your project:
```bash
npm install ollama
```

### Implementation
In your TypeScript code, you need to instantiate the Ollama client with the Tailscale URL so it knows where to send the API requests.

```typescript
import { Ollama } from 'ollama';

// 1. Initialize the client with the remote Tailscale IP
const ollama = new Ollama({ host: 'http://<TAILSCALE_SERVER_IP>:11434' });

async function runChat() {
  try {
    // 2. Send a prompt to the remote server
    const response = await ollama.chat({
      model: 'llama3', // replace with the model you want to use
      messages: [{ role: 'user', content: 'Explain quantum computing in one simple sentence.' }],
    });

    console.log("Response from server:");
    console.log(response.message.content);

  } catch (error) {
    console.error("Error communicating with the Ollama server:", error);
  }
}

runChat();
```
*(Be sure to replace `<TAILSCALE_SERVER_IP>` with the actual Tailscale IP of the host machine).*
```