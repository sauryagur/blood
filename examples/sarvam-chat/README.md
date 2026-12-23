# Blood Sarvam

A Blood client for Sarvam Chat Completions V2 and OpenAI-compatible Chat Completions. Both presets take an explicit credential. Call `Client.complete` for a buffered JSON reply or `Client.stream` for incremental server-sent events.

**Tested with Blood 0.0.19 and its matching `std-store`, using Clang 19 on Linux x86-64. Blood's TLS and cryptography are pre-alpha and unaudited. Do not use this client in production.** Use dummy credentials with development builds. [Blood security policy](https://github.com/anomalyco/blood/blob/v0.0.19/.github/SECURITY.md)

## Providers

| Constructor | URL | Authentication |
| --- | --- | --- |
| `sarvam.Client.sarvam(key)` | `https://api.sarvam.ai/v2/chat/completions` | `api-subscription-key` |
| `sarvam.Client.openai(base, token)` | `<base>/chat/completions` | `Authorization: Bearer <token>` |

Pass the versioned API base, such as `https://api.openai.com/v1`, without the final `/chat/completions` path, query, or fragment. Use an HTTPS base you trust with real credentials. The preset trims trailing slashes. The library makes one POST with no retry or redirect layer and sends `Connection: close` so the reactor uses a fresh connection. The application provides `http.Client`. Use `http.Client.Reactor` for live streaming and keep its HTTPS and public-IP defaults for provider calls. [Sarvam V2 reference](https://docs.sarvam.ai/api-reference/chat/chat-completions-v2) · [OpenAI Chat Completions reference](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create)

## Requests and replies

Build a request with a model and the conversation history.

```blood
let request = sarvam.Request {
    model: "sarvam-105b-conversations",
    messages: [sarvam.message("user", "Say hello in Hindi.")],
}
let reply = client.complete(request)?
```

Read each `reply.choices` element by its `index`. The assistant text is in `choice.message.content`, which can be absent on a function-call reply. Each `choice.message.tool_calls` entry carries its provider ID, type, function name and argument string. The argument string is JSON-encoded by the provider and may contain invalid JSON or values outside your schema.

Set `Request.tools` to function declarations as JSON objects, and optionally set `Request.tool_choice`. For example, add this tool to the vector using `std.json.Value.parse` on the object below.

```json
{
  "type": "function",
  "function": {
    "name": "lookup",
    "description": "Look up the weather for a city.",
    "parameters": {
      "type": "object",
      "properties": { "city": { "type": "string" } },
      "required": ["city"]
    }
  }
}
```

Use `tool_choice` values such as `"auto"`, `"none"`, `"required"`, or `{"type":"function","function":{"name":"lookup"}}` where supported by the model. To continue after your application handles a call, append the assistant message with its `tool_calls`, then append a message with `role: "tool"`, its `tool_call_id` and the result as `content`. Supply these as JSON values in `Request.messages`. The client treats returned function names and arguments as data. The application decides which names it accepts and validates the complete arguments before acting. [OpenAI function calling guide](https://developers.openai.com/api/docs/guides/function-calling) · [Sarvam function tool parameters](https://docs.sarvam.ai/api-reference/chat/chat-completions-v2)

## Streaming and failures

```blood
client.stream(request) { chunk =>
    for choice in chunk.choices {
        if choice.delta.content is .Some(text) {
            transcript.push(text)
        }
    }
}?
```

The callback runs synchronously as each SSE payload arrives. Append text by choice index and collect function fragments by the pair of choice index and tool index. Preserve the IDs and types when present, and append the supplied function-name and argument fragments in order. Wait for success before consuming a complete call. A chunk can have zero choices. Success requires the SSE message `data: [DONE]` followed by a blank line. Chunks already delivered remain available if the stream later fails.

| `sarvam.Error` | Meaning |
| --- | --- |
| `InvalidCredential` | The credential is empty or fails HTTP header validation. |
| `InvalidBaseUrl` | The configured base contains a query or fragment. |
| `Transport { cause }` | The HTTP client failed to open, frame, or read the response. The underlying HTTP error is available. |
| `HttpStatus { status }` | The HTTP status is outside 200–299, regardless of whether its body is JSON. |
| `ResponseTooLarge { max }` | A buffered completion exceeded the HTTP client’s default response limit. |
| `InvalidJson { cause }` | The completion or SSE payload could not be decoded into its expected shape. |
| `InvalidEventStream { at }` | The HTTP SSE parser rejected the framing or UTF-8, or hit a line or event limit. |
| `UnexpectedEnd` | The HTTP body finished before the SSE terminator. |

## Consumer example

Copy the provided [chat example](examples/chat.blood) into the consumer's source directory. It accepts a provider, model and prompt, and streams text to stdout. The OpenAI provider also accepts an optional versioned base URL. The example sets up the reactor and reads `SARVAM_API_KEY` or `OPENAI_API_KEY` in the application. The library itself reads no environment variables.

Use this manifest shape for the example. Use the full commit ID that contains this directory. When testing from a fork, update the Git URL to match. A consumer that supplies its own HTTP services must grant the HTTP dependency's capabilities and its transitives. The example depends on `http` directly, so its transitive grants start at `http`. With only `sarvam` as a direct dependency, use the paths emitted by `blood pkg add` under `sarvam`.

```blood
Package {
    name: "chat_example"
    entry: "chat_example.main"
    caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio]
    deps: [
        Dep { name: "sarvam", source: .Git { url: "https://github.com/anomalyco/blood.git", rev: "FULL_COMMIT_SHA", path: "examples/sarvam-chat" }, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    ]
    grants: [
        Grant { via: ["http", "schedule"], caps: [.Clock] }
        Grant { via: ["http", "tls"], caps: [.Fs] }
        Grant { via: ["http", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```

```sh
blood pkg lock
blood check
blood build chat_example.main -o /tmp/blood-sarvam-chat
/tmp/blood-sarvam-chat sarvam sarvam-105b-conversations 'Say hello in Hindi.'
```

For a local HTTP fixture, run `/tmp/blood-sarvam-chat loopback fixture 'Hello' http://127.0.0.1:PORT/v1`. This mode uses its built-in dummy key and confines the configurable HTTP endpoint to the loopback address. A fixture should serve `POST /v1/chat/completions` with SSE and terminate with `data: [DONE]\n\n`.

## Library checks

From this directory, with the pinned compiler and Clang available:

```sh
export BLOOD_CPU=generic
blood pkg lock
blood test --dev --timeout 15
blood check
blood lint
```

`BLOOD_CPU=generic` avoids the Blood 0.0.19 Linux development-link failure with GNU ld. The native tests start loopback listeners and use dummy credentials. They check both authorization headers and the JSON request shape, a buffered function-call reply, fragmented SSE text and function arguments, delivery before the server finishes, and typed failures.
