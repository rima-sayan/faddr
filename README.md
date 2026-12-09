# FAddr

[![CodeFactor](https://www.codefactor.io/repository/github/kido5217/faddr/badge)](https://www.codefactor.io/repository/github/kido5217/faddr)
[![GitHub top language](https://img.shields.io/github/languages/top/kido5217/faddr)](https://www.python.org/)
[![PyPI - Python Version](https://img.shields.io/pypi/pyversions/faddr)](https://pypi.org/project/faddr/)
[![GitHub](https://img.shields.io/github/license/kido5217/faddr)](https://opensource.org/licenses/MIT)

FAddr is a Python program for parsing configuration of network devices such as Juniper and Cisco routers and storing gathered data in database.

## Installation

Use the package manager [pip](https://pip.pypa.io/en/stable/) to install faddr.

```bash
pip install faddr
```

## Usage

Generate database:

```bash
faddr-db
```

Find ip address termination point:

```bash
faddr 10.20.30.1
```

## REST API

The same install also ships a query daemon:

```bash
faddr-rest
```

It listens on `0.0.0.0:8000` by default. Host, port and worker count can be
overridden through environment variables (`faddr_` prefix, `__` for nesting,
a `.env` file is also read), e.g. `FADDR_API__HOST=127.0.0.1` or
`FADDR_API__PORT=9000`.

Offline API documentation is served by the daemon itself: Swagger UI at `/docs`
and ReDoc at `/redoc`.

API v0 endpoints (prefix `/api/v0`):

- `GET /api/v0/?network=10.20.30.1` — find one network, pass
  `include_static=true` to include static routes
- `POST /api/v0/` with a JSON body such as
  `{"networks": ["10.20.30.1"], "include_static": true}` — batch search

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

Please make sure to update tests as appropriate.

## License

[MIT](https://choosealicense.com/licenses/mit/)
