## GCP에 k8s 여러(multi) cluster 구축 및 접속환경 구성

***
### 1. gcp 환경 설정
#### 1.1 계정 생성 (상세설명 생략)  
#### 1.2 pc에 gcp sdk 설치
* windows : https://cloud.google.com/sdk/docs/quickstart-windows
* macos   : https://cloud.google.com/sdk/docs/quickstart-macos
#### 1.3 pc에서 gcp login
* cmd 창에서 `gcloud auth login` 수행
* 팝업되는 browser에서 로그인 수행
#### 1.4 default project로 project 설정
* 프로젝트 리스트 조회 `gcloud projects lists`
* 프로젝트 설정 `gcloud config set project #projectid` --> example : `gcloud config set project lucky-science-326007`
* 설정프로젝트 확인 `gcloud config list`
***

### 2. VM 생성 및 k8s 클러스터 설정
#### 2.1 VM 생성 
* cka-console VM 생성한다. (ubuntu 계정의 rsa 키 생성하여 웹서버를 뛰워 k8s node VM 생성되면서 공개키를 가져갈 수 있게 한다.)
  * ``` gcloud compute instances create  cka-console --zone=us-central1-a  --machine-type=e2-medium  --image=ubuntu-1804-bionic-v20210928   --image-project=ubuntu-os-cloud   --boot-disk-size=50GB  --metadata-from-file=startup-script-url=https://raw.githubusercontent.com/k8s-certification/CKA/main/auto/cka_console_ssh.sh ```

* k8s-master, k8s-worker1, hk8s-master, hk8s-worker1 생성한다. (console VM의 공개키 설정하며, master와 worker 패키지 설치한다.)
  * ``` gcloud compute instances create k8s-master k8s-worker1 hk8s-master hk8s-worker1 --zone=us-central1-a  --machine-type=e2-medium  --image=ubuntu-1804-bionic-v20210928   --image-project=ubuntu-os-cloud   --boot-disk-size=50GB --metadata-from-file=startup-script-url=https://raw.githubusercontent.com/k8s-certification/CKA/main/auto/k8s_node_ssh.sh ```

  * 수행결과 
  <pre><code>   NAME             ZONE       MACHINE_TYPE  PREEMPTIBLE  INTERNAL_IP  EXTERNAL_IP     STATUS
  k8s-master    us-central1-a    e2-medium                  10.128.0.3  34.68.238.103   RUNNING
  k8s-worker1   us-central1-a    e2-medium                  10.128.0.4  35.239.133.59   RUNNING
  hk8s-master   us-central1-a    e2-medium                  10.128.0.5  34.66.52.180    RUNNING
  hk8s-worker1  us-central1-a    e2-medium                  10.128.0.6  35.225.10.244   RUNNING
</code></pre>

#### 2.2 Console VM에서 ssh 연결을 확인한다.
* Console VM (cka-console)에 접속하여 /etc/hosts 파일 수정한다.
  * `gcloud compute ssh ubuntu@cka-console`
  * `sudo vi ~/etc/hosts`
  ```
  10.128.0.3 k8s-master
  10.128.0.4 k8s-worker1
  10.128.0.5 hk8s-master
  10.128.0.6 hk8s-worker1
  ```

* Console VM에서 각 k8s node(k8s-master, k8s-worker1, hk8s-master, hk8s-worker1) 접속을 확인한다.
  * ```ssh k8s-master, ssh k8s-worker1, ....```


### 3. k8s 클러스터 구축 확인 및 여러(multi) cluster 접속환경 구축

#### 3.1 k8s 클러스터 구축 확인 및 join 
* Console VM에서  명령 수행을 디폴트로 한다.
* 각 master에 설치여부 및 상태를 확인하고, worker node에 join 명령어를 수행한다.
  * `ssh k8s-master "sudo kubectl get node"` 명령어로 초기 설치확인한다.
  * `ssh k8s-master "sudo cat ~root/join_token" > k8s-master-join` join 명령어 추출한다.
  * `ssh k8s-worker1 "sudo $( cat k8s-master-join)"` worker node에 join 명령어 수행한다.
  * `ssh k8s-master "sudo kubectl get node"` join된 node상태 조회한다.
* hk8s cluster 설치여부 및 상태를 확인하고, worker node에 join 명령어를 수행한다.
  * `ssh hk8s-master "sudo kubectl get node"`
  * `ssh hk8s-master "sudo cat ~root/join_token" > hk8s-master-join`
  * `ssh hk8s-worker1 "sudo $( cat hk8s-master-join)"`
  * `ssh hk8s-master "sudo kubectl get node"`

#### 3.2 여러(multi) cluster 접속환경 구축
* 현재 생성된 클러스터에 Console VM에서 kubectl 명령 수행이 되지 않는다. (설정을 아직 안했음)
  * `kubectl get node` 로 확인

* 자동 구성 스크립트를 다운로드 받아 권한 수정하여 수행한다.
  * `curl -LO https://raw.githubusercontent.com/k8s-certification/CKA/main/auto/access_multi_k8s.sh`
  * `chmod 755 access_multi_k8s.sh`
  * `./access_multi_k8s.sh`

* 아래 명령어로 여러 cluster 접속환경이 구성되었는지 확인한다.
  * `kubectl config get-contexts`
  * 잘 안되었을 경우, 다운받은 스크립트 내용을 참조하여 구성해본다. ([참고URL](https://github.com/k8s-certification/CKA/wiki/CKA-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95---Step-By-Step) )
