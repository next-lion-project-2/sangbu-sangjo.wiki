# nginx & PM2를 이용한 EC2 배포 vs Elastic Beanstalk

## **1. 개념 정리🧹**

  > - ### **nginx** <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;apache의 C10K 문제점을 해결하기 위해 도입된 Event-Driven 구조를 가지고 있는 **웹서버**이다. 여기서 C10K는 동접자가 1만명이 넘어갈 때의 경우를 뜻하므로, nginx가 효율성 측면에서 뛰어나다는 점을 유추할 수 있다.<br> <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;실제로, apache는 클라이언트의 요청마다 process나 thread를 생성하는 구조이며 각 처리가 완료될 때까지 대기 상태를 유지한다. 반면에, nginx는 고정된 process를 생성하여 그 내부에서 **_비동기 방식으로 task를 처리하므로 흐름이 끊기지 않는다._** 이것이 바로 Event-Driven 구조를 뜻한다. 
 
  > - ### **PM2** <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;일반적으로 Node.js 파일의 실행을 위해서는 $node [파일명]이다. 다만, 이 경우 터미널을 종료한다면 서버 역시 종료가 된다. 이를 보완하여 **_백그라운드에서도 실행할 수 있게끔 도와주는 패키지_** 가 있으며 "노드 프로세스 매니징 툴"이라고도 한다. Forever, Nodemon도 여기에 속하는데 PM2는 이들의 장점을 극대화했다. <br> <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;실행된 프로세스 목록과 함께 현재 해당 프로세스의 상태와 실행된 시간 및 재시작 횟수 등을 파악할 수 있다. 또한, 디버깅이나 업데이트를 위해 서비스를 잠시 중단한 경우에도 PM2를 이용해 효율적으로 관리할 수 있다. 그 밖에 로그 확인, 클러스터 모드 실행, 모니터링도 가능하다.

  > - ### **EC2** <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Amazon Elastic Compute Cloud. AWS의 대표적인 서비스로, **_독립된 가상의 컴퓨터를 임대해준다._** 사용자가 아마존 머신 이미지(AMI)로 부팅하여 "인스턴스"라 불리는 가상 머신을 통해 원하는 서비스를 스케일링이 가능하게끔 제공한다. 자율적으로 서버의 실행 및 종료를 제어할 수 있으며 비용 역시 실행된 시간을 기준으로 지불되기에 "Elastic"이라는 단어가 붙는다. 

  > - ### **Elastic Beanstalk** <br>
  >  > AWS Elastic Beanstalk는 Start-up의 시간과 돈을 절약할 수 있는 플랫폼. <br> <br>
  >  > 코드를 업로드하기만 하면 Elastic Beanstalk가 용량 프로비저닝, 로드 밸런싱, 자동 크기 조정부터 시작하여 애플리케이션 상태 모니터링에 이르기까지 배포를 자동으로 처리합니다. 이 뿐만 아니라 애플리케이션을 실행하는 데 필요한 AWS 리소스를 완벽하게 제어할 수 있으며 언제든지 기본 리소스에 액세스할 수 있습니다. <br> <br>
  >  > 추가 비용 없이 애플리케이션을 저장 및 실행하는 데 필요한 AWS 리소스에 대해서만 요금을 지불하면 됩니다.

***


## **2. EB(Elastic Beanstalk)📝**

  > - ### **Provisioning의 결정체** <br>
  >  > - 인스턴스(EC2) 및 OS 설치
  >  > - 웹어플리케이션 소프트웨어 구성
  >  > - 오토 스케일링 구성
  >  > - 로드 밸런서 구성
  >  > - 업데이트 배포 및 버전 관리
  >  > - 모니터링 관리 설정

  > - ### **Beanstalk의 구성** <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;어플리케이션(Application) + 환경(Environment)으로 구성, 어플리케이션을 만들고 하위에 환경을 구성한다. 

  > - ### **_express_ 배포과정** <br>
  >  > - eb init

  > - ### **_react_ 배포과정** <br>
  >  > - eb init 

***
참고
  - https://velog.io/@ksso730/Nginx-Apache-%EB%B9%84%EA%B5%90 <br>
  - https://blog.outsider.ne.kr/1197 <br>
  - https://goddaehee.tistory.com/179 <br> 
  - https://www.bespinglobal.com/introduction-aws-beanstalk/ <br>
  - https://yonguri.tistory.com/35 <br>
  - https://hy2on.tistory.com/111 <br>
  - https://docs.aws.amazon.com/ko_kr/elasticbeanstalk/latest/dg/create_deploy_nodejs_express.html <br>
  - https://velog.io/@ausg/AWS-Beanstalk-%EB%A7%9B%EC%9E%88%EA%B2%8C-%EC%BD%94%EB%93%9C-%EC%97%85%EB%A1%9C%EB%93%9C%ED%95%98%EA%B8%B0 <br> 