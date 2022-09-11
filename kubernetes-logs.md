## kubernetes logs

```
2022-09-11T09:05:19.0389539Z Requested labels: self-hosted
2022-09-11T09:05:19.0389654Z Job defined at: hemanth22/jenkins-nginx/.github/workflows/kubernetes.yml@refs/heads/develop
2022-09-11T09:05:19.0389676Z Waiting for a runner to pick up this job...
2022-09-11T09:05:19.5638263Z Job is about to start running on the runner: kubecentos (repository)
2022-09-11T09:05:25.6842223Z Current runner version: '2.296.1'
2022-09-11T09:05:25.6853938Z Runner name: 'kubecentos'
2022-09-11T09:05:25.6854600Z Runner group name: 'Default'
2022-09-11T09:05:25.6856918Z Machine name: 'kubecentos'
2022-09-11T09:05:25.6858868Z ##[group]GITHUB_TOKEN Permissions
2022-09-11T09:05:25.6859309Z Actions: write
2022-09-11T09:05:25.6859439Z Checks: write
2022-09-11T09:05:25.6859565Z Contents: write
2022-09-11T09:05:25.6859748Z Deployments: write
2022-09-11T09:05:25.6859863Z Discussions: write
2022-09-11T09:05:25.6859977Z Issues: write
2022-09-11T09:05:25.6860092Z Metadata: read
2022-09-11T09:05:25.6860198Z Packages: write
2022-09-11T09:05:25.6860312Z Pages: write
2022-09-11T09:05:25.6860437Z PullRequests: write
2022-09-11T09:05:25.6860572Z RepositoryProjects: write
2022-09-11T09:05:25.6860824Z SecurityEvents: write
2022-09-11T09:05:25.6860959Z Statuses: write
2022-09-11T09:05:25.6861079Z ##[endgroup]
2022-09-11T09:05:25.6865758Z Secret source: Actions
2022-09-11T09:05:25.6866265Z Prepare workflow directory
2022-09-11T09:05:25.7820858Z Prepare all required actions
2022-09-11T09:05:25.8102386Z Getting action download info
2022-09-11T09:05:26.2551517Z Download action repository 'actions/checkout@v3' (SHA:2541b1294d2704b0964813337f33b291d3f8596b)
2022-09-11T09:05:28.7851831Z ##[group]Run actions/checkout@v3
2022-09-11T09:05:28.7852124Z with:
2022-09-11T09:05:28.7852351Z   repository: hemanth22/jenkins-nginx
2022-09-11T09:05:28.7853259Z   token: ***
2022-09-11T09:05:28.7853526Z   ssh-strict: true
2022-09-11T09:05:28.7853737Z   persist-credentials: true
2022-09-11T09:05:28.7853992Z   clean: true
2022-09-11T09:05:28.7854139Z   fetch-depth: 1
2022-09-11T09:05:28.7854295Z   lfs: false
2022-09-11T09:05:28.7854440Z   submodules: false
2022-09-11T09:05:28.7854603Z   set-safe-directory: true
2022-09-11T09:05:28.7854759Z ##[endgroup]
2022-09-11T09:05:29.0471504Z Syncing repository: hemanth22/jenkins-nginx
2022-09-11T09:05:29.0474717Z ##[group]Getting Git version info
2022-09-11T09:05:29.0476558Z Working directory is '/home/vagrant/actions-runner/_work/jenkins-nginx/jenkins-nginx'
2022-09-11T09:05:29.0477681Z [command]/usr/bin/git version
2022-09-11T09:05:29.0478226Z git version 2.31.1
2022-09-11T09:05:29.0479979Z ##[endgroup]
2022-09-11T09:05:29.0503105Z Temporarily overriding HOME='/home/vagrant/actions-runner/_work/_temp/f1a1e3d6-83c0-464d-9e3f-97c44580de6c' before making global git config changes
2022-09-11T09:05:29.0504124Z Adding repository directory to the temporary git global config as a safe directory
2022-09-11T09:05:29.0505778Z [command]/usr/bin/git config --global --add safe.directory /home/vagrant/actions-runner/_work/jenkins-nginx/jenkins-nginx
2022-09-11T09:05:29.0508129Z [command]/usr/bin/git config --local --get remote.origin.url
2022-09-11T09:05:29.0524283Z https://github.com/hemanth22/jenkins-nginx
2022-09-11T09:05:29.0534889Z ##[group]Removing previously created refs, to avoid conflicts
2022-09-11T09:05:29.0537166Z [command]/usr/bin/git rev-parse --symbolic-full-name --verify --quiet HEAD
2022-09-11T09:05:29.0573789Z refs/heads/develop
2022-09-11T09:05:29.0589109Z [command]/usr/bin/git checkout --detach
2022-09-11T09:05:29.0681962Z HEAD is now at 335efa7 Update kubernetes.yml
2022-09-11T09:05:29.0684146Z [command]/usr/bin/git rev-parse --symbolic-full-name --branches
2022-09-11T09:05:29.0727367Z refs/heads/develop
2022-09-11T09:05:29.0742848Z [command]/usr/bin/git branch --delete --force develop
2022-09-11T09:05:29.0797884Z Deleted branch develop (was 335efa7).
2022-09-11T09:05:29.0803677Z [command]/usr/bin/git rev-parse --symbolic-full-name --remotes=origin
2022-09-11T09:05:29.0857217Z refs/remotes/origin/develop
2022-09-11T09:05:29.0858345Z refs/remotes/origin/main
2022-09-11T09:05:29.0859202Z ##[endgroup]
2022-09-11T09:05:29.0859601Z ##[group]Cleaning the repository
2022-09-11T09:05:29.0867357Z [command]/usr/bin/git clean -ffdx
2022-09-11T09:05:29.0921400Z [command]/usr/bin/git reset --hard HEAD
2022-09-11T09:05:29.0972505Z HEAD is now at 335efa7 Update kubernetes.yml
2022-09-11T09:05:29.0979929Z ##[endgroup]
2022-09-11T09:05:29.0983380Z ##[group]Disabling automatic garbage collection
2022-09-11T09:05:29.0989979Z [command]/usr/bin/git config --local gc.auto 0
2022-09-11T09:05:29.1044969Z ##[endgroup]
2022-09-11T09:05:29.1046064Z ##[group]Setting up auth
2022-09-11T09:05:29.1053162Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2022-09-11T09:05:29.1103942Z [command]/usr/bin/git submodule foreach --recursive git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :
2022-09-11T09:05:29.1781868Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2022-09-11T09:05:29.1833207Z [command]/usr/bin/git submodule foreach --recursive git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :
2022-09-11T09:05:29.2607840Z [command]/usr/bin/git config --local http.https://github.com/.extraheader AUTHORIZATION: basic ***
2022-09-11T09:05:29.2769530Z ##[endgroup]
2022-09-11T09:05:29.2771301Z ##[group]Fetching the repository
2022-09-11T09:05:29.2774188Z [command]/usr/bin/git -c protocol.version=2 fetch --no-tags --prune --progress --no-recurse-submodules --depth=1 origin +9f9864615d60e5eab43861e6316a1139a3fe9225:refs/remotes/origin/develop
2022-09-11T09:05:29.9168671Z remote: Enumerating objects: 12, done.        
2022-09-11T09:05:29.9209557Z remote: Counting objects:   8% (1/12)        
2022-09-11T09:05:29.9237843Z remote: Counting objects:  16% (2/12)        
2022-09-11T09:05:29.9251329Z remote: Counting objects:  25% (3/12)        
2022-09-11T09:05:29.9251790Z remote: Counting objects:  33% (4/12)        
2022-09-11T09:05:29.9253077Z remote: Counting objects:  41% (5/12)        
2022-09-11T09:05:29.9257523Z remote: Counting objects:  50% (6/12)        
2022-09-11T09:05:29.9257999Z remote: Counting objects:  58% (7/12)        
2022-09-11T09:05:29.9258347Z remote: Counting objects:  66% (8/12)        
2022-09-11T09:05:29.9258726Z remote: Counting objects:  75% (9/12)        
2022-09-11T09:05:29.9260480Z remote: Counting objects:  83% (10/12)        
2022-09-11T09:05:29.9261565Z remote: Counting objects:  91% (11/12)        
2022-09-11T09:05:29.9261924Z remote: Counting objects: 100% (12/12)        
2022-09-11T09:05:29.9262291Z remote: Counting objects: 100% (12/12), done.        
2022-09-11T09:05:29.9262682Z remote: Compressing objects:  25% (1/4)        
2022-09-11T09:05:29.9263058Z remote: Compressing objects:  50% (2/4)        
2022-09-11T09:05:29.9263897Z remote: Compressing objects:  75% (3/4)        
2022-09-11T09:05:29.9264627Z remote: Compressing objects: 100% (4/4)        
2022-09-11T09:05:29.9265296Z remote: Compressing objects: 100% (4/4), done.        
2022-09-11T09:05:29.9299459Z remote: Total 5 (delta 2), reused 0 (delta 0), pack-reused 0        
2022-09-11T09:05:29.9396935Z From https://github.com/hemanth22/jenkins-nginx
2022-09-11T09:05:29.9398469Z  + 335efa7...9f98646 9f9864615d60e5eab43861e6316a1139a3fe9225 -> origin/develop  (forced update)
2022-09-11T09:05:29.9440854Z ##[endgroup]
2022-09-11T09:05:29.9446324Z ##[group]Determining the checkout info
2022-09-11T09:05:29.9448625Z ##[endgroup]
2022-09-11T09:05:29.9450712Z ##[group]Checking out the ref
2022-09-11T09:05:29.9463748Z [command]/usr/bin/git checkout --progress --force -B develop refs/remotes/origin/develop
2022-09-11T09:05:29.9550245Z Warning: you are leaving 1 commit behind, not connected to
2022-09-11T09:05:29.9551866Z any of your branches:
2022-09-11T09:05:29.9552645Z 
2022-09-11T09:05:29.9553354Z   335efa7 Update kubernetes.yml
2022-09-11T09:05:29.9555041Z 
2022-09-11T09:05:29.9556739Z If you want to keep it by creating a new branch, this may be a good time
2022-09-11T09:05:29.9557883Z to do so with:
2022-09-11T09:05:29.9558536Z 
2022-09-11T09:05:29.9559712Z  git branch <new-branch-name> 335efa7
2022-09-11T09:05:29.9561239Z 
2022-09-11T09:05:29.9585237Z Switched to a new branch 'develop'
2022-09-11T09:05:29.9588503Z Branch 'develop' set up to track remote branch 'develop' from 'origin'.
2022-09-11T09:05:29.9591323Z ##[endgroup]
2022-09-11T09:05:29.9715490Z [command]/usr/bin/git log -1 --format='%H'
2022-09-11T09:05:29.9872862Z '9f9864615d60e5eab43861e6316a1139a3fe9225'
2022-09-11T09:05:30.0517825Z ##[group]Run echo Hello, world!
2022-09-11T09:05:30.0518066Z [36;1mecho Hello, world![0m
2022-09-11T09:05:30.0531711Z shell: /usr/bin/bash -e {0}
2022-09-11T09:05:30.0532136Z ##[endgroup]
2022-09-11T09:05:30.0697507Z Hello, world!
2022-09-11T09:05:30.0738367Z ##[group]Run kubectl delete -f jenkins.configmap.yaml
2022-09-11T09:05:30.0739051Z [36;1mkubectl delete -f jenkins.configmap.yaml[0m
2022-09-11T09:05:30.0739393Z [36;1mkubectl delete -f jenkins-patch.yaml[0m
2022-09-11T09:05:30.0739731Z [36;1mkubectl delete -f jenkins-service.yaml[0m
2022-09-11T09:05:30.0747466Z shell: /usr/bin/bash -e {0}
2022-09-11T09:05:30.0747631Z ##[endgroup]
2022-09-11T09:05:30.1378297Z configmap "jenkins-config" deleted
2022-09-11T09:05:30.2137181Z deployment.apps "jenkins" deleted
2022-09-11T09:05:30.4088954Z service "jenkins" deleted
2022-09-11T09:05:30.4347942Z ##[group]Run kubectl apply -f jenkins.configmap.yaml
2022-09-11T09:05:30.4348211Z [36;1mkubectl apply -f jenkins.configmap.yaml[0m
2022-09-11T09:05:30.4353011Z shell: /usr/bin/bash -e {0}
2022-09-11T09:05:30.4353132Z ##[endgroup]
2022-09-11T09:05:30.7212085Z configmap/jenkins-config created
2022-09-11T09:05:30.7270872Z ##[group]Run kubectl apply -f jenkins-patch.yaml
2022-09-11T09:05:30.7271458Z [36;1mkubectl apply -f jenkins-patch.yaml[0m
2022-09-11T09:05:30.7283612Z shell: /usr/bin/bash -e {0}
2022-09-11T09:05:30.7284047Z ##[endgroup]
2022-09-11T09:05:30.9899149Z deployment.apps/jenkins created
2022-09-11T09:05:31.0170016Z ##[group]Run sleep 280
2022-09-11T09:05:31.0170518Z [36;1msleep 280[0m
2022-09-11T09:05:31.0184208Z shell: /usr/bin/bash -e {0}
2022-09-11T09:05:31.0184767Z ##[endgroup]
2022-09-11T09:10:11.0361326Z ##[group]Run kubectl exec -it deployment.apps/jenkins -- nginx -t
2022-09-11T09:10:11.0362079Z [36;1mkubectl exec -it deployment.apps/jenkins -- nginx -t[0m
2022-09-11T09:10:11.0386200Z shell: /usr/bin/bash -e {0}
2022-09-11T09:10:11.0386756Z ##[endgroup]
2022-09-11T09:10:11.1456695Z Unable to use a TTY - input is not a terminal or the right kind of file
2022-09-11T09:10:11.2258610Z nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
2022-09-11T09:10:11.2259650Z nginx: configuration file /etc/nginx/nginx.conf test is successful
2022-09-11T09:10:11.2304535Z ##[group]Run kubectl apply -f jenkins-service.yaml
2022-09-11T09:10:11.2304776Z [36;1mkubectl apply -f jenkins-service.yaml[0m
2022-09-11T09:10:11.2311658Z shell: /usr/bin/bash -e {0}
2022-09-11T09:10:11.2311798Z ##[endgroup]
2022-09-11T09:10:11.4669946Z service/jenkins created
2022-09-11T09:10:11.4861770Z ##[group]Run kubectl get all
2022-09-11T09:10:11.4862114Z [36;1mkubectl get all[0m
2022-09-11T09:10:11.4872832Z shell: /usr/bin/bash -e {0}
2022-09-11T09:10:11.4873117Z ##[endgroup]
2022-09-11T09:10:11.7743294Z NAME                           READY   STATUS    RESTARTS   AGE
2022-09-11T09:10:11.7761092Z pod/jenkins-5f88d9495f-vrdx2   1/1     Running   0          4m40s
2022-09-11T09:10:11.7763264Z 
2022-09-11T09:10:11.7765046Z NAME                 TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)                       AGE
2022-09-11T09:10:11.7767133Z service/jenkins      LoadBalancer   10.106.68.148   <pending>     8080:31066/TCP,80:31748/TCP   0s
2022-09-11T09:10:11.7769699Z service/kubernetes   ClusterIP      10.96.0.1       <none>        443/TCP                       47m
2022-09-11T09:10:11.7771126Z 
2022-09-11T09:10:11.7772251Z NAME                      READY   UP-TO-DATE   AVAILABLE   AGE
2022-09-11T09:10:11.7774363Z deployment.apps/jenkins   1/1     1            1           4m41s
2022-09-11T09:10:11.7775054Z 
2022-09-11T09:10:11.7776678Z NAME                                 DESIRED   CURRENT   READY   AGE
2022-09-11T09:10:11.7779029Z replicaset.apps/jenkins-5f88d9495f   1         1         1       4m41s
2022-09-11T09:10:11.7841553Z ##[group]Run echo Add other actions to build,
2022-09-11T09:10:11.7850658Z [36;1mecho Add other actions to build,[0m
2022-09-11T09:10:11.7851536Z [36;1mecho test, and deploy your project.[0m
2022-09-11T09:10:11.7869989Z shell: /usr/bin/bash -e {0}
2022-09-11T09:10:11.7870624Z ##[endgroup]
2022-09-11T09:10:11.7976607Z Add other actions to build,
2022-09-11T09:10:11.7980363Z test, and deploy your project.
2022-09-11T09:10:11.8180469Z Post job cleanup.
2022-09-11T09:10:11.9923291Z [command]/usr/bin/git version
2022-09-11T09:10:11.9923549Z git version 2.31.1
2022-09-11T09:10:11.9969967Z Temporarily overriding HOME='/home/vagrant/actions-runner/_work/_temp/b66d002f-a42a-483d-a170-51e8aabbbd91' before making global git config changes
2022-09-11T09:10:11.9972919Z Adding repository directory to the temporary git global config as a safe directory
2022-09-11T09:10:11.9976195Z [command]/usr/bin/git config --global --add safe.directory /home/vagrant/actions-runner/_work/jenkins-nginx/jenkins-nginx
2022-09-11T09:10:12.0116056Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2022-09-11T09:10:12.0259060Z [command]/usr/bin/git submodule foreach --recursive git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :
2022-09-11T09:10:12.1553523Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2022-09-11T09:10:12.1557873Z http.https://github.com/.extraheader
2022-09-11T09:10:12.1560482Z [command]/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
2022-09-11T09:10:12.1639161Z [command]/usr/bin/git submodule foreach --recursive git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :
2022-09-11T09:10:12.2739991Z Cleaning up orphan processes

```