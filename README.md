<p align="center">
  <img src="./assets/hamza-younsi.png" width="144" alt="Hamza Younsi">
</p>

<h1 align="center">Hamza Younsi</h1>

<p align="center">
  <strong>Backend &amp; systems developer</strong><br>
  <a href="mailto:hamzayounsi006@gmail.com">Email</a> · <a href="https://leetcode.com/u/hamzayounsi/">LeetCode</a>
</p>

I write **Go** to decode radar data and track moving objects. I also work in **C and C++**, building tools that handle network requests, launch processes, and connect them through pipes.

## Tracking in Go

What happens when two sensors report the same object at the same time, then one goes quiet?

My [tracking library](https://github.com/younsihamza/tracking_library) uses Kalman filters to estimate position and velocity from noisy measurements. It can track multiple objects, match new readings to existing tracks, and retire tracks that go stale.

The [two-sensor example](https://github.com/younsihamza/tracking_library/blob/main/examples/stream/main.go) shows how a service can keep predicting through gaps and reject readings that arrive too late. To try it from the repository root, run `go run ./examples/stream`.

## More projects

| Project | What it does |
| --- | --- |
| [Radar240](https://github.com/younsihamza/cat240) · Go | Decodes ASTERIX CAT 240 radar video from packet captures and streams it over WebSockets. |
| [Webserv](https://github.com/s888n/webserver) · C++ | Serves HTTP/1.1 requests from multiple clients using I/O multiplexing. I worked on request parsing and response handling with the team. |
| [Minishell](https://github.com/younsihamza/minishell) · C | Runs shell commands, connects processes with pipes, and handles redirection and here-documents. |
| [Inception](https://github.com/younsihamza/inception) · Docker | Runs NGINX, WordPress, and MariaDB in separate containers with persistent storage managed through Docker Compose. |
