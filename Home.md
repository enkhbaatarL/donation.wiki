# Dockerize

## Docker tookbox 설치
### Docker image 생성
Dockerfile url:
https://github.com/enkhbaatarL/donation/blob/master/donate-user/Dockerfile 

* jar 파일은 본인 jar 파일명으로 변경

### Build dockerfile
docker build -f Dockerfile -t donate .
### Run docker image
docker run -p 11007:11007 donate

# eksctl(kubectl 포함) 설치
https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/getting-started-eksctl.html
# aws cli 설치
### aws에서 access key 다운받는다.
AWS서비스 => 보안, 자격 증명 및 규정 준수 아래 IAM => 사용자 => TEAM1 => 보안자격증명 탭 => 액세스 키
### aws configure 하여 다운 받은 파일 내용을 아래와 같이 입력한다.
$ aws configure
AWS Access Key ID [None]: AKIAT6IQHQ7SJCE5LAPE

AWS Secret Access Key [None]: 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

Default region name [None]: ap-northeast-2

Default output format [None]: json

### Cluster 연동
$aws eks --region ap-northeast-2 update-kubeconfig --name team1-cluster

### Cluster  연동 확인
$ kubectl get nodes


# Kubernetes On AWS | AWS Kubernetes Tutorial | AWS EKS Tutorial | AWS Training | Edureka
https://www.youtube.com/watch?v=6H5sXQoJiso

# Amazon EKS
https://docs.aws.amazon.com/eks/latest/userguide/getting-started-console.html