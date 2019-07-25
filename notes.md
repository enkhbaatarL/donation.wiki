j.mp/2019cna3
https://okdevtv.com/mib/aws/eks


to do
 - kenu
 - github project uusgeh
 - add members

http://whitfin.io/speeding-up-maven-docker-builds/


MSA 사용
 - 서로 comm  하도록 한다
 
 
 
github 
 - issue tracking
 - issue complete -> close issue
 
 http://j.mp/2019cna3


01. install kube and aws cli

1.create access key and download

2. 
$ aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: ap-northeast-2
Default output format [None]: json

3. 
aws eks --region ap-northeast-2 update-kubeconfig --name team1-cluster

4. 
https://amazon-eks.s3-us-west-2.amazonaws.com/cloudformation/2019-02-11/amazon-eks-nodegroup.yaml

5. copy arn and apply
apiVersion: v1
kind: ConfigMap
metadata:
  name: aws-auth
  namespace: kube-system
data:
  mapRoles: |
    - rolearn: <ARN of instance role (not instance profile)>
      username: system:node:{{EC2PrivateDNSName}}
      groups:
        - system:bootstrappers
        - system:nodes
		
		
docker build -f Dockerfile -t merchant .
docker run -p 11001:11001 merchant

docker-machine ls --> IP 확인

docker tag c3d86123d8b1 ebaatar/merchant:0.1

docker login -u ebaatar

docker push ebaatar/merchant:0.1



kubectl.exe create -f .\donate-service.yaml



How to create Docker Image and run Java App (Spring Boot Jar) in a Docker Engine | Tech Primers
https://www.youtube.com/watch?v=FlSup_eelYE

Learn Docker in 12 Minutes
https://www.youtube.com/watch?v=YFl2mCHdv24





Set-ExecutionPolicy Bypass -Scope Process -Force; `iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))


jx create cluster eks --cluster-name=team1-cluster --skip-installation=true


export AWS_ACCESS_KEY_ID=AKIAT6IQHQ7SJCE5LAPE
export AWS_SECRET_ACCESS_KEY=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


jx install --provider=eks --domain=team1.cloud --default-environment-prefix=team1-cluster





api token for jx
5ae0528c5cfcdd2c594bb75340beb08f9bd3aef2 - cicd
18422ca8371f0613bf8eabb33e17cfbe94a410ab - github


jenkins x account:
admin/32mIB.DTtpg7f5~maDuB2E6
complete install -> cannot access url

install jenkins on ubuntu(EC2)

How To Create AWS EC2 Instance | Connect And Access EC2 Instance through Putty And WinSCP
https://www.youtube.com/watch?v=Ce876F9soxA

install jenkins
https://www.youtube.com/watch?v=Uz9XDdR3eck



		
		
