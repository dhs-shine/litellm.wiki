![image](https://github.com/user-attachments/assets/aea7bcc3-c0e6-41ca-8f57-4e9e8079492b)
- KMS는 HSM에 KEK (Key Encryption Key)를 저장해 두고
  - 1. SDK 사용자에게 KEK로 Encryption된 DEK (Data Encryption KEy) + 암호화 안된 DEK를 리턴해주는 DEK 발급 기능
  - 2. 암호화된 DEK를 Descrypt 해주는 기능
- 위 두가지 기능을 제공함
- Encryption만 허용할거면 1에 대한 접근권한만 제공하고, Descryption만 허용할거면 2만 제공함
- 1, 2번 기능을 이용해서 DEK로 데이터 암호화 하고, 암호화된 DEK와 데이터와 KEK id를 저장하는 봉투암호화는 직접 구현해야함 (boto3(aws), oci 모두 미지원)
- 위 sdk들은 KEK로 DEK 발급하는 기능이랑 KEK로 DEK 암호화 해제하는 기능만 제공함
