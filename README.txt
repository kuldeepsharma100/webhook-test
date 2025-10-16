
# Instructions to Deploy Webhook Listener on EC2

1. SSH into your EC2 instance:
   ssh -i /path/to/key.pem ec2-user@<EC2-IP>

2. Install Python and Flask:
   sudo yum install python3 -y
   pip3 install flask

3. Upload this project folder to EC2 using SCP:
   scp -i /path/to/key.pem webhook_listener.zip ec2-user@<EC2-IP>:/home/ec2-user/

4. Unzip and run the Flask app:
   unzip webhook_listener.zip
   cd webhook_listener
   python3 app.py

5. Set up GitHub webhook:
   - Go to your GitHub repo → Settings → Webhooks
   - Add URL: http://<EC2-IP>:5000/webhook
   - Choose events and save

6. Check EC2 terminal for incoming webhook data.
