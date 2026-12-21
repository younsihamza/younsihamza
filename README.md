# <img src="./assets/radar.png" width="100%" alt="Hamza Younsi — Backend and systems developer working in Go, C and C++">

I build software that turns radar data into live streams and noisy sensor readings into tracks. I also like working closer to the operating system, from Unix pipes to HTTP servers.

## Featured project

### [Tracking Library](https://github.com/younsihamza/tracking_library) · Go

When two objects cross paths, which reading belongs to which object? My Go library pairs detections with tracks and uses Kalman filters to estimate each object's position and velocity. I check the results against Stone Soup, a Python tracking framework.

[**See the multi-object simulation →**](https://github.com/younsihamza/tracking_library/blob/main/examples/tracker/main.go) &nbsp; · &nbsp; [Read the guide](https://github.com/younsihamza/tracking_library/blob/main/docs/guide.md)

<details>
<summary>Try it locally with two sensors</summary>

Run the [streaming example](https://github.com/younsihamza/tracking_library/blob/main/examples/stream/main.go) to see what happens when a sensor goes quiet or a reading arrives late.

```sh
git clone https://github.com/younsihamza/tracking_library.git
cd tracking_library
go run ./examples/stream
```

</details>

## More projects

<table>
<tr>
<td width="50%" valign="top">

### [Radar240](https://github.com/younsihamza/cat240)

`Go` `WebSockets`

Decodes ASTERIX CAT 240 radar video from packet captures and streams it to connected clients.

</td>
<td width="50%" valign="top">

### [Webserv](https://github.com/s888n/webserver)

`C++` `HTTP/1.1`

I worked on request parsing and responses for our team's HTTP server, which uses I/O multiplexing.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Minishell](https://github.com/younsihamza/minishell)

`C` `Unix`

A shell that launches processes, connects them with pipes, and handles redirection and here-documents.

</td>
<td width="50%" valign="top">

### [Inception](https://github.com/younsihamza/inception)

`Docker` `NGINX`

Runs NGINX, WordPress, and MariaDB in separate containers with persistent storage through Docker Compose.

</td>
</tr>
</table>

<p align="center">
  <a href="mailto:hamzayounsi006@gmail.com"><strong>Email me</strong></a> &nbsp; · &nbsp;
  <a href="https://leetcode.com/u/hamzayounsi/">LeetCode</a> &nbsp; · &nbsp;
  <a href="https://github.com/younsihamza?tab=repositories">All repositories →</a>
</p>
