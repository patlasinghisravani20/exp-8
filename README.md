
# My First Repository in GitHub

## 1. Create Users

```bash
sudo useradd -m -s /bin/bash user-1
sudo useradd -m -s /bin/bash user-2
sudo useradd -m -s /bin/bash user-3
```

## 2. Verify Users

```bash
id user-1
id user-2
id user-3
```

## 3. Create Groups

```bash
sudo groupadd s3-support
sudo groupadd ec2-support
sudo groupadd ec2-admin
```

## 4. Verify Groups

```bash
getent group s3-support ec2-support ec2-admin
```

## 5. Create Directories

```bash
sudo mkdir -p /srv/s3-bucket /srv/ec2
```

## 6. Create Files

```bash
echo "quarterly report data" | sudo tee /srv/s3-bucket/report.txt
echo "running" | sudo tee /srv/ec2/i-001.state
```

## 7. List Directories

```bash
ls /srv/s3-bucket
sudo ls /srv/ec2
```

## 8. Set Ownership and Permissions for S3

```bash
sudo chown root:s3-support /srv/s3-bucket /srv/s3-bucket/report.txt
sudo chmod 750 /srv/s3-bucket
sudo chmod 640 /srv/s3-bucket/report.txt
```

## 9. Set Ownership and Permissions for EC2

```bash
sudo chown root:ec2-support /srv/ec2 /srv/ec2/i-001.state
sudo chmod 750 /srv/ec2
sudo chmod 640 /srv/ec2/i-001.state
```

## 10. Create EC2 Control Script

```bash
sudo tee /usr/local/bin/ec2-ctl > /dev/null <<'EOF'
#!/bin/bash

case "$1" in
    describe)
        cat /srv/ec2/i-001.state
        ;;
    start)
        echo running > /srv/ec2/i-001.state
        echo "i-001 started"
        ;;
    stop)
        echo stopped > /srv/ec2/i-001.state
        echo "i-001 stopped"
        ;;
    *)
        echo "usage: ec2-ctl describe|start|stop"
        ;;
esac
EOF
```

## 11. Set Script Permissions and Execute

```bash
sudo chmod 755 /usr/local/bin/ec2-ctl
sudo /usr/local/bin/ec2-ctl describe
```

## 12. Configure Sudo Permissions

```bash
echo '%ec2-admin ALL=(root) NOPASSWD: /usr/local/bin/ec2-ctl' | sudo tee /etc/sudoers.d/ec2-admin
```

```bash
sudo chmod 440 /etc/sudoers.d/ec2-admin
```

## 13. Add Users to Groups

```bash
sudo usermod -aG s3-support user-1
sudo usermod -aG ec2-support user-2
sudo usermod -aG ec2-admin user-3
```

## 14. Verify Group Membership

```bash
getent group s3-support ec2-support ec2-admin
```

## 15. Test User Permissions

### User-1

```bash
sudo -n /usr/bin/sudo -n -u user-1 /bin/ls /srv/s3-bucket

sudo -n /usr/bin/sudo -n -u user-1 /usr/bin/cat /srv/s3-bucket/report.txt

sudo -n /usr/bin/sudo -n -u user-1 /bin/ls /srv/ec2
```

### User-2

```bash
sudo -n /usr/bin/sudo -n -u user-2 /usr/bin/cat /srv/ec2/i-001.state

sudo -n /usr/bin/sudo -n -u user-2 /bin/ls /srv/s3-bucket
```
