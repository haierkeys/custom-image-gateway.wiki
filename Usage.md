Usage

- Using the Single-Service API

    Supports `Local Storage`, `OSS`, `Cloudflare R2`, `Amazon S3`, and `MinIO`.

    Modify [config.yaml](config/config.yaml#http-port)

    Change `http-port` and `auth-token` options.

    Start the gateway program.

    The API gateway address is `http://{IP:PORT}/api/upload`

    The API access token is the content of `auth-token`.

- Using the Multi-User Public Service API

    Supports `OSS`, `Cloudflare R2`, and `Amazon S3`.

    Modify [config.yaml](config/config.yaml#user)

    Change `http-port` and `database`.

    Also, set `user.is-enable` and `user.register-is-enable` to `true`.

    Start the gateway program.

    Access the `WebGUI` at `http://{IP:PORT}` to configure user registration.

    ![Image](https://github.com/user-attachments/assets/39c798de-b243-42c1-a75a-cd179913fc49)

    The API gateway address is `http://{IP:PORT}/api/user/upload`.

    Click on `WebGUI` to copy API configuration and obtain setup details.

### Configuration Instructions

The default configuration file is named _config.yaml_. Place it in the _root directory_ or the _config_ directory.

For more configuration details, refer to:

- [Configuration File - Chinese Comments](config/config.yaml)
- [Configuration File - English Comments](config/config-en.yaml)
