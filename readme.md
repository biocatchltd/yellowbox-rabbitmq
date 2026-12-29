# yellowbox-rabbitmq

Yellowbox service that runs [RabbitMQ](https://www.rabbitmq.com/) in Docker for black-box tests. Derived from [Yellowbox](https://github.com/biocatchltd/yellowbox) (`yellowbox.extras.rabbit_mq`).

## Installation

```bash
pip install yellowbox-rabbitmq
```

Python 3.14 or later is required. Docker is required to run the service. The client is [Pika](https://pika.readthedocs.io/en/stable/), which is installed with the package.

## Usage

```python
from yellowbox.clients import docker_client

from yellowbox_rabbitmq import RabbitMQService


def test_black_box():
    with docker_client() as client, RabbitMQService.run(client) as rabbit:
        with rabbit.connection() as connection:
            channel = connection.channel()
            channel.queue_declare("my-queue")
            channel.basic_publish("", "my-queue", body=b"hello")
```

To use `reset_state()`, which deletes the queues between tests, start the service with `enable_management=True`.

## License

MIT. See [LICENSE](LICENSE).
