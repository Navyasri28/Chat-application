# Real-Time Chat App (Python + FastAPI)

A lightweight real-time chat application built using **Python** and **FastAPI**.  
This project demonstrates basic system design concepts and efficient use of data structures.

---

## Features

- 1:1 real-time messaging  
- Offline message support  
- Group chat  
- Online/Offline user status  
- Multi-device support  

---

## Installation

### 1. Install Dependencies

```bash
pip install -r requirements.txt
2. Start the Server
uvicorn server.main:app --host 0.0.0.0 --port 8000 --reload
3. Run Clients (Open Multiple Terminals)
# Terminal 1
python client/client.py alice
# Terminal 2
python client/client.py bob
