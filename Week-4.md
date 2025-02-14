# Lab 4-1 S3 Server-Side Encryption

### Deliverable 1
![image](https://github.com/user-attachments/assets/7d126e6f-eb55-4e57-939c-a0f3bd167ea0)

### Deliverable 2
![image](https://github.com/user-attachments/assets/febdb4f5-0fde-449f-a049-7dd2a956cee9)

### Deliverable 3
![image](https://github.com/user-attachments/assets/60d82025-aabe-4de1-8f50-41764561c113)

### Deliverable 4
![image](https://github.com/user-attachments/assets/90c57823-23a5-4dbb-ab72-e08f79c4e3b6)

# Lab 4-2 S3 Client Side Encryption

### Deliverable 1
![image](https://github.com/user-attachments/assets/4c4ee34d-aba8-4d13-96e1-b04fa9643780)

### Deliverable 2
![image](https://github.com/user-attachments/assets/a0760000-bd67-4492-bf78-80aa97a87cc6)

### Tech Journal
```
# Uploading
aws s3 cp --sse-c --sse-c-key <key> <file> <s3 destination>

# Downloading
aws s3 cp fileinyourdirectory yourS3name --sse-c --sse-c-key yourkey
```


