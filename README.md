# echo-boot

A Spring Boot demo that sends GET and POST requests to [Postman Echo](https://postman-echo.com), checks the responses, and exits.

## Run

Use JDK 25 and an internet connection.

```sh
./build.sh
./run.sh
```

The demo checks that the GET response has no value for `data` and that the POST response echoes `hello world` from [data.yaml](src/main/resources/data.yaml). If both checks pass, it logs `Echo Done`.
