# My FastAPI Application

This project explains how to use the docker on reComputer box. Docker is an open-source platform used to automate the deployment, scaling, and management of applications inside lightweight, portable containers. Containers allow developers to package applications and their dependencies together in a consistent environment, ensuring that they run smoothly across different computing environments.

## Features

- Fast and lightweight
- Responsive design
- Modern UI components
- RESTful API endpoints

## Getting Started

### Prerequisites

- Python 3.7+
- pip

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/LJ-Hao/Use_Docker_on_reComputer_Raspberrypi.git
   cd my_app
   ```

2. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```

### Running the Application

To run the application locally:

```bash
uvicorn src.main:app --reload
```

The application will be available at `http://localhost:8000`.

### Running with Docker

1. Build the Docker image:
   ```bash
   docker build -t my-fastapi-app .
   ```

2. Run the container:
   ```bash
   docker run -p 8000:8000 my-fastapi-app
   ```

The application will be available at `http://localhost:8000`.

## API Endpoints

- `GET /` - Home page
- `GET /items/{item_id}` - Get item by ID

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.