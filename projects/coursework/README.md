# Earlier projects in networking and machine learning

## A multi-client chat server in C

For a two-person computer networks project at Northern Arizona University, I worked on a chat server using TCP sockets. Each connection had its own thread. The server needed to keep accepting messages from other people while one client waited for input.

My contributions included the message format, the client’s send and receive handlers and work on the server’s connection handler. My teammate and I integrated those pieces into one client and server.

Two separate problems show up in that design. TCP gives you a stream of bytes, so the client and server need a shared way to recognize each message. We used a binary message format. The threads also need to agree on who is connected, even if one client disconnects while another sends a message. We used mutexes to coordinate access to shared state.

I like comparing this with my [chess engine](../chess/README.md). Chess uses a line-based protocol between two programs on one machine. The chat project moved that communication across a network and added multiple clients at once.

## WillowWatt, campus energy forecasting

I worked on a three-person capstone with Willow to forecast near-term electricity demand on NAU’s North Campus. The goal was to give building operators a chance to anticipate peak demand before it happened.

My part included building a random forest regression model in Python with scikit-learn and exporting it to ONNX so the forecast could be used outside the training environment. It was a useful lesson in taking a model from an experiment into another team’s software.

[NAU’s WillowWatt project page](https://sce.nau.edu/capstone/projects/CS/2025/WillowWatt_S25/) · [Back to my profile](../../README.md)
