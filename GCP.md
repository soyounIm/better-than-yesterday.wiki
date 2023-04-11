
## Connect GCP via SSH

1. Create SSH Keys [[korean](https://cloud.google.com/compute/docs/connect/create-ssh-keys?hl=ko)]
    - ssh-keygen -t rsa -f ~/.ssh/rsa-gcp-key -C account@mail -b 2048
    - cat ~/.ssh/rsa-gcp-key.pub
2. Register public key
    - Setting -> Metadata -> paste Key -> Save 
3. ssh -i [ 기존에 만든 ssh 키 파일 위치(예: ~/.ssh/rsa_gcp_key ] USERNAME@EXTERNAL_IP
    ssh -i ~/.ssh/rsa-gcp-key 계정@ip주소

[Reference](https://earth-95.tistory.com/54)
