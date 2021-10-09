## GCP에 k8s 여러(multi) cluster 구축 및 접속환경 구성 - Step By Step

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
* k8s-master, k8s-worker1, hk8s-master, hk8s-worker1, cka-console(kubectl용도) 생성한다.
  * `gcloud compute instances create k8s-master k8s-worker1 hk8s-master hk8s-worker1 cka-console --zone=us-central1-a  --machine-type=e2-medium  --image=ubuntu-1804-bionic-v20210928   --image-project=ubuntu-os-cloud   --boot-disk-size=50GB`
  * 수행결과 
  <pre><code>   NAME             ZONE       MACHINE_TYPE  PREEMPTIBLE  INTERNAL_IP  EXTERNAL_IP     STATUS
  k8s-master    us-central1-a    e2-medium                  10.128.0.2  34.68.238.103   RUNNING
  k8s-worker1   us-central1-a    e2-medium                  10.128.0.3  35.239.133.59   RUNNING
  hk8s-master   us-central1-a    e2-medium                  10.128.0.4  34.66.52.180    RUNNING
  hk8s-worker1  us-central1-a    e2-medium                  10.128.0.5  35.225.10.244   RUNNING
  cka-console   us-central1-a    e2-medium                  10.128.0.6  35.192.187.232  RUNNING
</code></pre>

#### 2.2 k8s cluster 생성 (2 cluster 생성)
* k8s 클러스터 설치할 VM(4개)에 접속한다.
  * `gcloud compute ssh ubuntu@k8s-master`
* master VM에 k8s 설치
  * `sudo -i`
  * `bash <(curl -s https://raw.githubusercontent.com/killer-sh/cks-course-environment/master/cluster-setup/latest/install_master.sh)`
* worker VM에 k8s 설치
  * `sudo -i`
  * `bash <(curl -s https://raw.githubusercontent.com/killer-sh/cks-course-environment/master/cluster-setup/latest/install_worker.sh)`
* worker에서 master에 조인 수행
  * master 설치 후 나온 join 문자열 복사하여 worker에서 수행한다. 
    * `kubeadm join ...........`
  * 실수로 master 설치 화면을 닫았을 때에는 master node에 접속하여 아래명령 수행
    * `kubeadm token create -—print-join-command —-ttl 0`
* master node 에서 조인되는 워커 노드 확인
  * `kubectl get nodes`

* 다른클러스터 생성도 위와 같이 수행한다. ( hk8s-master, hk8s-worker1)
* 뒤에 ssh 설정작업을 위하여 수행 중인 terminal은 종료시키지 않는다.
* 뒤에 scp 작업 편의를 위하여 kubeconfig파이를 ubuntu 계정으로 이동시킨다.
  * `cp .kube/config ~ubuntu/kubeconfig && chown ubuntu:ubuntu ~ubuntu/kubeconfig`
***

### 3. 여러(multi) cluster 접속환경 구축   
#### 3.1 vm간 ssh 설정 (기본 계정 ubuntu 활용)
* cka-console에 접속하여 /etc/hosts 파일 수정한다.
  * 'gcloud compute ssh ubuntu@cka-console`
  * `sudo vi ~/etc/hosts`
  <pre><code>10.128.0.2 k8s-master
  10.128.0.3 k8s-worker1
  10.128.0.4 hk8s-master
  10.128.0.5 hk8s-worker1
  </code></pre>
	 
	
* ssh 공개키쌍을 생성하고, 공개키를 출력한다.
  * `ssh-keygen -t rsa`
  * `cat ~/.ssh/id_rsa.pub`
	 
* 각 시스템에 ubuntu 계정에 public key를 등록한다. (위 문자열 .... 부분에 복사하고 엔터하면 authorized_keys 하단에 복사됨.)
  * ubuntu계정으로 전환한다. ( 현재 상황으로는 exit 명령 수행한후, 접속계정 확인 후, 아래명령수행)
  * public key를 등록한다.
  <pre><code> cat >> ~/.ssh/authorized_keys`
	 ...................................
	 Ctrl+C 입력으로 빠져나옴.
  </code></pre>	 

* cka-console에서 각 시스템에 ssh로 접속한다.
  * `ssh k8s-master`

#### 3.2 console-vm에 multi-cluster 접속환경 구축
* kubectl 설치 (참고 : https://kubernetes.io/ko/docs/tasks/access-application-cluster/configure-access-multiple-clusters/)
  * `curl -LO https://dl.k8s.io/release/v1.21.0/bin/linux/amd64/kubectl`
  * `sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl`
* yq 설치  (참고 : https://mikefarah.gitbook.io/yq/#snap )
  * `sudo snap install yq`
	 
* scp로 각 클러스터의 kube-config 파일을 다운로드한다.
<pre><code>mkdir .kube
scp k8s-master:~/kubeconfig ~/.kube/config1
scp hk8s-master:~/kubeconfig ~/.kube/config2</code></pre>	 

* 추가할 cluster의 인증정보를 파일를 (ca.crt, admin.pub, admin.key) 추출한다.
<pre><code>cd .kube
cat config2 | yq e '.clusters[0].cluster.certificate-authority-data' - | base64 -d > ca.crt
cat config2 | yq e '.users[0].user.client-certificate-data' - | base64 -d > admin.pub
cat config2 | yq e '.users[0].user.client-key-data' - | base64 -d > admin.key </code></pre>
	 
* default 클러스터 config1파일에 추가 클러스터(클러스터, user, context) 정보를 명령어를 수행하여 삽입합니다.
<pre><code>kubectl config --embed-certs=true --kubeconfig=config1 set-cluster hk8s-cluster --server=https://10.128.0.4:6443 --certificate-authority=./ca.crt  
kubectl config --embed-certs=true --kubeconfig=config1 set-credentials hk8s-admin --client-certificate=./admin.pub --client-key=./admin.key
kubectl config --kubeconfig=config1 set-context hk8s-admin --cluster=hk8s-cluster --user=hk8s-admin</code></pre>   
* 등록내역 확인
<pre><code>kubectl --kubeconfig=config1 config get-contexts</code></pre>  
   

* 확인하고, 디폴트 설정 디렉토리에 복사합니다.
<pre><code>kubectl --kubeconfig=config1 config get-contexts
kubectl --kubeconfig=config1 get node
kubectl --kubeconfig=config1 config use-context hk8s-admin
kubectl --kubeconfig=config1 get node
cp config1 ~/.kube/config</code></pre>    

* 최종확인한다.
<pre><code>kubectl get node
kubectl config get-contexts
kubectl config use-context k8s-admin
kubectl get node
</code></pre>
