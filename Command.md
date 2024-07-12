MEMO of Command

## AWS CLI 
#### aws cli 사용위해 액세스 키 등록
`aws configure`

<액세스 키>

<시크릿 키>

ap-northeast-1

json 혹은 text

`aws configure --profile <프로파일명>` 별도 프로파일 지정 가능


#### aws 액세스키의 현황 리스트 

`aws configure list`
`aws configure list-profiles`

#### 아래 파일에서 엑세스키 로그인 내용 삭제 
`cd /home/cloudshell-user`
`sudo vi .aws/credentials`
`sudo vi .aws/config`

#### SNS > 푸시 알람 > 플랫폼 애플리케이션 조사
##### 리스트 조회
`aws sns list-platform-applications`

#### arn 추출
`aws sns list-platform-applications --region ap-northeast-1 >> sns-list-platform-applications.txt`
`cat sns-list-platform-applications.txt | grep "PlatformApplicationArn" | awk '{print $2}' >> sns-platform-application-arns.txt`

#### 삭제 명령
 `aws sns delete-platform-application --platform-application-arn <value>`

#### (삭제 확인용)
`aws sns get-platform-application-attributes --platform-application-arn <value>`

#### S3에 저장 및 다운로드

`aws s3 cp s3://bucketname/index.html ./` 

`aws s3 cp s3://bucketname/c1/ ./ --recursive`

#### CLB 정보 추출 (ALB는 elbv2 사용)
aws elb describe-load-balancers
aws elb describe-account-limits
aws elb describe-load-balancer-policies 
aws elb describe-load-balancer-policy-types
aws elb describe-tags --load-balancer-names <value>
aws elb describe-instance-health --load-balancer-name <value>
aws elb describe-load-balancer-attributes --load-balancer-name <value>

(전제조건) 명령 수행하는 IAM 유저는 다음 권한 필요
ElasticLoadBalancingReadOnly

출처 
https://docs.aws.amazon.com/cli/latest/reference/elb/
https://docs.aws.amazon.com/cli/latest/reference/elbv2/

#### IAM mfa 설정여부 확인
`aws iam list-mfa-devices --user-name <value>`























