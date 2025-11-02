# Deploy Node.js Express Backend on EC2 (Without Docker)

This guide walks you through deploying a simple Express.js backend directly on an EC2 instance without using Docker or any container orchestration.

## Prerequisites
- AWS Account
- Basic knowledge of SSH and Linux commands

---

## Step 1: Launch an EC2 Instance

1. **Log in to AWS Console**
   - Navigate to EC2 Dashboard

2. **Launch Instance**
   - Click "Launch Instance"
   - **Name**: `express-backend-server`
   - **AMI**: Select **Amazon Linux 2023** or **Ubuntu Server 22.04 LTS**
   - **Instance Type**: `t2.micro` (Free tier eligible)
   - **Key Pair**: Create new or select existing key pair (save the `.pem` file)
   
3. **Configure Security Group**
   - Create a new security group with the following rules:
     - **SSH**: Port 22 (Source: Your IP)
     - **HTTP**: Port 80 (Source: 0.0.0.0/0)
     - **Custom TCP**: Port 3000 (Source: 0.0.0.0/0) - For Node.js app
   
4. **Launch Instance**
   - Click "Launch Instance"
   - Wait for instance state to be "Running"

---

## Step 2: Connect to EC2 Instance

### For Windows (using Git Bash or PowerShell):
```bash
# Set proper permissions for the key file
chmod 400 your-key.pem

# Connect to EC2
ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
```

### For Amazon Linux 2023:
```bash
ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
```

### For Ubuntu:
```bash
ssh -i "your-key.pem" ubuntu@your-ec2-public-ip
```

---

## Step 3: Install Node.js and npm on EC2

### For Amazon Linux 2023:
```bash
# Update system packages
sudo yum update -y

# Install Node.js (using NodeSource repository)
curl -fsSL https://rpm.nodesource.com/setup_18.x | sudo bash -
sudo yum install -y nodejs

# Verify installation
node --version
npm --version
```

### For Ubuntu:
```bash
# Update system packages
sudo apt update
sudo apt upgrade -y

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Verify installation
node --version
npm --version
```

---

## Step 4: Transfer Application Files to EC2

### Option 1: Using SCP (Secure Copy)
From your local machine:
```bash
# Copy files to EC2
scp -i "your-key.pem" index.js ec2-user@your-ec2-public-ip:~/
scp -i "your-key.pem" package.json ec2-user@your-ec2-public-ip:~/
```

### Option 2: Using Git (Recommended)
On EC2 instance:
```bash
# Install git
sudo yum install git -y  # For Amazon Linux
# OR
sudo apt install git -y  # For Ubuntu

# Clone your repository
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

### Option 3: Manual File Creation
On EC2 instance:
```bash
# Create directory
mkdir express-backend
cd express-backend

# Create index.js
nano index.js
# Paste the content and save (Ctrl+X, then Y, then Enter)

# Create package.json
nano package.json
# Paste the content and save
```

---

## Step 5: Install Dependencies and Run Application

```bash
# Navigate to application directory
cd express-backend  # or wherever your files are

# Install dependencies
npm install

# Run the application
node index.js
```

Your app should now be running on port 3000!

---

## Step 6: Access Your Application

Open your browser and navigate to:
```
http://your-ec2-public-ip:3000/api/hello
```

You should see:
```json
{
  "message": "Hello from backend!",
  "timestamp": "2025-11-02T...",
  "server": "Express.js"
}
```

---

## Step 7: Keep Application Running (Production Setup)

### Option 1: Using PM2 (Recommended for Production)

```bash
# Install PM2 globally
sudo npm install -g pm2

# Start application with PM2
pm2 start index.js --name express-backend

# View running processes
pm2 list

# View logs
pm2 logs

# Make PM2 start on system reboot
pm2 startup
pm2 save

# Stop application
pm2 stop express-backend

# Restart application
pm2 restart express-backend
```

### Option 2: Running in Background with nohup

```bash
# Run in background
nohup node index.js > app.log 2>&1 &

# Check if running
ps aux | grep node

# View logs
tail -f app.log

# Stop application (find PID and kill)
ps aux | grep node
kill <PID>
```

---

## Step 8: (Optional) Configure Nginx as Reverse Proxy

For production, it's recommended to use Nginx as a reverse proxy:

```bash
# Install Nginx
sudo yum install nginx -y  # Amazon Linux
# OR
sudo apt install nginx -y  # Ubuntu

# Start Nginx
sudo systemctl start nginx
sudo systemctl enable nginx

# Configure Nginx
sudo nano /etc/nginx/conf.d/express-backend.conf
```

Add the following configuration:
```nginx
server {
    listen 80;
    server_name your-domain.com;  # or use your EC2 public IP

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

```bash
# Test Nginx configuration
sudo nginx -t

# Restart Nginx
sudo systemctl restart nginx
```

Now access your app at: `http://your-ec2-public-ip/api/hello`

---

## Troubleshooting

### Application not accessible:
1. Check Security Group allows port 3000 (or 80 if using Nginx)
2. Check if application is running: `ps aux | grep node`
3. Check application logs: `pm2 logs` or `tail -f app.log`

### Port already in use:
```bash
# Find process using port 3000
sudo lsof -i :3000

# Kill the process
kill -9 <PID>
```

### EC2 instance stops after closing SSH:
- Use PM2 or nohup to keep the app running after disconnecting

---

## Cost Optimization Tips

1. **Use t2.micro or t3.micro** for free tier eligibility
2. **Stop instance when not in use** to avoid charges
3. **Use Elastic IP** if you need a static IP (first one is free when instance is running)
4. **Set up CloudWatch alarms** to monitor usage
5. **Use Auto Scaling** for production workloads

---

## Security Best Practices

1. **Keep system updated**: `sudo yum update -y` regularly
2. **Use strong key pairs** and keep them secure
3. **Limit Security Group rules** to only necessary ports
4. **Use IAM roles** instead of hardcoding credentials
5. **Enable CloudWatch logging** for monitoring
6. **Set up HTTPS** with SSL certificate (Let's Encrypt)
7. **Use environment variables** for sensitive data

---

## Next Steps

- Add more API endpoints to your application
- Set up a custom domain name with Route 53
- Configure HTTPS with SSL certificate
- Set up monitoring with CloudWatch
- Implement CI/CD with GitHub Actions or AWS CodePipeline
- Add a database (RDS, DynamoDB)
- Implement load balancing with Application Load Balancer

---

## Useful Commands

```bash
# Check Node.js version
node --version

# Check npm version
npm --version

# View running Node processes
ps aux | grep node

# Check available memory
free -h

# Check disk space
df -h

# View system logs
sudo journalctl -xe

# Monitor server resources
top
```

---

## Summary

You've successfully deployed a Node.js Express backend on EC2 without Docker! The application is running directly on the EC2 instance using Node.js runtime. This approach is simple and suitable for small applications and learning purposes.

For production applications, consider:
- Using PM2 for process management
- Setting up Nginx as reverse proxy
- Implementing proper logging and monitoring
- Adding automated deployments
- Using environment-based configurations
