Real-Time Chat App using Python & FastAPI

A lightweight and scalable real-time chat system built to showcase strong System Design concepts and efficient use of Data Structures.

Key Capabilities

Private 1-to-1 Messaging (User routing via HashMap)

Message Queue for Offline Users (Implemented using Deque)

Group Conversations (Managed through Set-based membership)

User Presence Tracking (Online/Offline indicators)

Support for Multiple Devices per User

🔧 Installation & Execution
1️⃣ Install Required Packages
pip install -r requirements.txt
2️⃣ Start the Backend Server
uvicorn server.main:app --host 0.0.0.0 --port 8000 --reload
3️⃣ Launch Chat Clients

Open separate terminal windows:

# Terminal 1
python client/client.py alice
# Terminal 2
python client/client.py bob
💡 Available Commands

Send Direct Message:

@bob Hello!

Enter a Group:

/join devs

Send Message to Group:

#devs Hi Team!

