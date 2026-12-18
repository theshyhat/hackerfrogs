# URL
https://training.olicyber.it/challenges#challenge-11
# Concept
* scripting responses to network services
* Pwntools
# Method of solve
* we are given an arbitrary networking port to connect to
* when we connect, we are asked to convert data to different formats
  * hexadecimal
  * base64
  * binary
* when we send the data back, we need to send in JSON format: `{"answer":"data"}`
