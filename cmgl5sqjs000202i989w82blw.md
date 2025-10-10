---
title: "AWS remote machine UI access"
datePublished: Fri Oct 10 2025 18:07:36 GMT+0000 (Coordinated Universal Time)
cuid: cmgl5sqjs000202i989w82blw
slug: aws-remote-machine-ui-access
cover: https://cdn.hashnode.com/res/hashnode/image/upload/v1760122856467/e7ce3d7d-2a7d-4ba0-9859-d3862e9a9053.png
ogImage: https://cdn.hashnode.com/res/hashnode/image/upload/v1760119643257/5fe3e06d-99c6-465f-bd49-fc41a61a1946.png
tags: console-acess

---

**complete step-by-step guide** to access a **GUI desktop on an Ubuntu EC2 instance via Remote Desktop (RDP)** — starting from launching the instance to connecting from your PC using Git Bash or Remote Desktop.

---

## ✅ STEP 1: **Launch Ubuntu EC2 Instance**

1. Go to **AWS EC2 Console**.
    
2. Click **Launch Instance**.
    
3. Choose an AMI: **Ubuntu Server 20.04 LTS or 22.04 LTS**
    
4. Choose instance type: **t2.medium** or better (for GUI to work smoothly).
    
5. Select/Create **Key Pair (.pem)** – download it securely.
    
6. **Network Settings**:
    
    * Allow **SSH (port 22)** from your IP
        
    * Allow **RDP (port 3389)** from your IP — **(important for GUI access)**
        
7. Launch the instance.
    

---

## ✅ STEP 2: **Connect to the Instance via SSH (Git Bash)**

1. Open **Git Bash** on your computer.
    
2. Navigate to where your `.pem` file is saved:
    
    ```python
    cd /path/to/your/pem/file
    ```
    
3. Run:
    
    ```python
    chmod 400 your-key.pem
    ssh -i your-key.pem ubuntu@<EC2-public-IP>
    ```
    

---

## ✅ STEP 3: **Install Desktop GUI (XFCE) and xRDP**

In the SSH session:

```python
# Update and install XFCE desktop
sudo apt update
sudo apt install xfce4 -y

# Install xRDP server
sudo apt install xrdp -y

# Enable and start xRDP
sudo systemctl enable xrdp
sudo systemctl start xrdp
```

---

## ✅ STEP 4: **Configure Desktop Session for RDP**

Set XFCE as the session for RDP:

```python
echo "startxfce4" > ~/.xsession
```

For safety, also set it for the `ubuntu` user:

```python
sudo su - ubuntu
echo "startxfce4" > ~/.xsession
exit
```

---

## ✅ STEP 5: **Set a Password for Ubuntu User (RDP Requires It)**

```python
sudo passwd ubuntu
```

Choose a strong password — you’ll use this in Remote Desktop.

---

## ✅ STEP 6: **Ensure Port 3389 is Open**

Check your EC2 **Security Group**:

* Add inbound rule:
    
    * Type: **RDP**
        
    * Port: **3389**
        
    * Source: **Your IP address** (`x.x.x.x/32`) — for security
        

---

## ✅ STEP 7: **Connect Using Remote Desktop**

* On **Windows**:
    
    1. Open **Remote Desktop Connection**
        
    2. Enter: `public-ip-of-ec2`
        
    3. Username: `ubuntu`
        
    4. Password: the one you set
        
* On **Mac/Linux**: Use **Remmina**, **Microsoft Remote Desktop**, etc.
    

---

## 🎯 Optional: Verify xRDP Status

You can check if xRDP is active:

```python
sudo systemctl status xrdp
```

---

## ✅ Summary Checklist

| Step | Done? |
| --- | --- |
| EC2 Ubuntu instance launched | ✅ |
| SSH working via Git Bash | ✅ |
| GUI installed (XFCE) | ✅ |
| xRDP installed and running | ✅ |
| Port 3389 open in Security Group | ✅ |
| Password set for `ubuntu` user | ✅ |
| Remote Desktop connection works | ✅ |
| ec2 machine shuold atleast 2cps and 4GM ram | ✅ |

---