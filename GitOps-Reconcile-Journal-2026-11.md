# GitOps Reconcile Journal · 2026-11

## 2026-11-08T20:17:28+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:42515046685:1 -->

Latest completed Action: success at 2026-11-08T19:41:55Z; release evidence: Degraded. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/42515046685. Inspection: https://github.com/re8ch/service-backend/actions/runs/42519295123.
- networking-helm-among-clusters-hub-credential-broker sha256:60ce6f8501b07c4916ad3ac67bb78e8dbe5a6b2d12caf06ea9cc7e095c27113b healthy health=healthy
- networking-helm-among-clusters-agent-among-clusters sha256:6356bc4d04b941fc9a31cc236fd4a11c74edbb55e5f82e91c433590f26deddcd healthy health=healthy
- networking-native-kube-api sha256:fde00000739eefa5fc14b8e8964a360232804c8480bfa2455ec29a43b2068daa healthy health=healthy
- networking-helm-public-edge-manager-regional-routing sha256:0bca6e3c9778209cf3747ca55c452e81131ba7464c06a7cca8988324b1cd9ab1 healthy health=healthy
- networking-native-kube-system sha256:67d388817a564b2e20f80003b37cc5220bb56d29cc3387214c16b84eeb672e5b degraded health=degraded
- networking-native-headlamp sha256:fdb2cb76426d85c2b7d30b8d312932a167640c40407b85314f126ecef3f6ffea healthy health=healthy
- networking-helm-cilium-kube-system sha256:a51c21b2c4c7c0a38011a6d72c5ce5974c35db41a074e31bb204f4f68357112c degraded health=degraded
- networking-helm-among-clusters-hub-kube-system sha256:4362be13ef96d9d0962b2edcaaa7c924d16ba7173fcefcc2d2532ca8336d6240 healthy health=healthy
- networking-helm-among-clusters-hub-among-clusters sha256:aa7eb3439c39946699ed465c329ee8138d1f80bb7c3c2b179e4e916445ca85b6 healthy health=healthy
- networking-native-re8ch-secretary sha256:17b524485e42d63ae13bdda3bdd58005298a9dc13458d8a23e1eb36b222304da healthy health=healthy
- networking-native-cert-manager sha256:ea0e655711dcde04bae6d2f6ffd4c7e0c95b1ec2bf52b4ed58f8874816a2f5fe healthy health=healthy

- Source: `pillars-infra/network-gitops`
- State: `Degraded`
- Action: `Observe Only`
- Revision: `b1b39fe7184890fcded0563a3efcf98cae6b486a`
- Source run: `42515046685` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:42515046685:1`

## 2026-11-08T20:24:07+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:7b7873f0-d962-11f1-8b8c-20a40d30795e:42256812005 -->

Latest completed Action: success at 2026-11-06T17:18:39Z; release evidence: Degraded. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/42256812005. Inspection: https://github.com/re8ch/service-backend/actions/runs/42519772341.
- networking-helm-among-clusters-agent-among-clusters sha256:6356bc4d04b941fc9a31cc236fd4a11c74edbb55e5f82e91c433590f26deddcd aligned health=healthy
- networking-helm-among-clusters-hub-credential-broker sha256:60ce6f8501b07c4916ad3ac67bb78e8dbe5a6b2d12caf06ea9cc7e095c27113b aligned health=healthy
- networking-helm-among-clusters-hub-among-clusters sha256:aa7eb3439c39946699ed465c329ee8138d1f80bb7c3c2b179e4e916445ca85b6 aligned health=healthy
- networking-helm-among-clusters-hub-kube-system sha256:4362be13ef96d9d0962b2edcaaa7c924d16ba7173fcefcc2d2532ca8336d6240 aligned health=healthy
- networking-helm-cilium-kube-system sha256:a51c21b2c4c7c0a38011a6d72c5ce5974c35db41a074e31bb204f4f68357112c aligned health=degraded
- networking-helm-public-edge-manager-regional-routing sha256:7295351ee4ccf839d4bade2cc23edc2405c84e39071d8ce6b369b827567711fa aligned health=healthy
- networking-native-cert-manager sha256:ea0e655711dcde04bae6d2f6ffd4c7e0c95b1ec2bf52b4ed58f8874816a2f5fe aligned health=healthy
- networking-native-kube-api sha256:fde00000739eefa5fc14b8e8964a360232804c8480bfa2455ec29a43b2068daa aligned health=healthy
- networking-native-headlamp sha256:fdb2cb76426d85c2b7d30b8d312932a167640c40407b85314f126ecef3f6ffea aligned health=healthy
- networking-native-re8ch-secretary sha256:17b524485e42d63ae13bdda3bdd58005298a9dc13458d8a23e1eb36b222304da aligned health=healthy
- networking-native-kube-system sha256:67d388817a564b2e20f80003b37cc5220bb56d29cc3387214c16b84eeb672e5b aligned health=degraded

- Source: `pillars-infra/network-gitops`
- State: `Degraded`
- Action: `Observe Only`
- Revision: `c63541243b4401435a64b053f80019ca9e1db9fb`
- Source run: `42256812005` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:7b7873f0-d962-11f1-8b8c-20a40d30795e:42256812005`
- Release: `435781508`
- Kubernetes receipt: `gitops-events/release-7b7873f0-d962-11f1-8b8c-20a40d30795e`

## 2026-11-08T23:14:14+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:42527873968:1 -->

Latest completed Action: failure at 2026-11-08T22:09:05Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/42527873968. Inspection: https://github.com/re8ch/service-backend/actions/runs/42534133272.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `2a7a6a7659d37e4da3b70f0f7d9b8717ed681597`
- Source run: `42527873968` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:42527873968:1`

## 2026-11-09T02:46:22+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:42539726363:1 -->

Latest completed Action: failure at 2026-11-09T00:21:29Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/42539726363. Inspection: https://github.com/re8ch/service-backend/actions/runs/42552683448.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `ea6ef8ef44a757561a2d909abd485d965ae165de`
- Source run: `42539726363` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:42539726363:1`

## 2026-11-09T21:03:03+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:42610854124:1 -->

Latest completed Action: failure at 2026-11-09T11:40:27Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/42610854124. Inspection: https://github.com/re8ch/service-backend/actions/runs/42698643164.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `ea6ef8ef44a757561a2d909abd485d965ae165de`
- Source run: `42610854124` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:42610854124:1`

## 2026-11-10T11:43:45+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:42806323215:1 -->

Latest completed Action: failure at 2026-11-10T11:18:17Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/42806323215. Inspection: https://github.com/re8ch/service-backend/actions/runs/42809710898.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `ea6ef8ef44a757561a2d909abd485d965ae165de`
- Source run: `42806323215` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:42806323215:1`

## 2026-11-11T14:09:14+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:43008863665:1 -->

Latest completed Action: failure at 2026-11-11T11:04:34Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/43008863665. Inspection: https://github.com/re8ch/service-backend/actions/runs/43035575048.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `ea6ef8ef44a757561a2d909abd485d965ae165de`
- Source run: `43008863665` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:43008863665:1`

## 2026-11-11T21:28:58+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:43039447707:1 -->

Latest completed Action: failure at 2026-11-11T14:33:35Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/43039447707. Inspection: https://github.com/re8ch/service-backend/actions/runs/43103318431.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `31b85f7c48a6a5212137b37489a0a59e35aedbc7`
- Source run: `43039447707` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:43039447707:1`

## 2026-11-12T18:27:28+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:43208667267:1 -->

Latest completed Action: failure at 2026-11-12T11:23:13Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/43208667267. Inspection: https://github.com/re8ch/service-backend/actions/runs/43279887852.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `31b85f7c48a6a5212137b37489a0a59e35aedbc7`
- Source run: `43208667267` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:43208667267:1`

## 2026-11-13T12:41:52+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:43414239801:1 -->

Latest completed Action: failure at 2026-11-13T11:05:59Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/43414239801. Inspection: https://github.com/re8ch/service-backend/actions/runs/43427231031.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `31b85f7c48a6a5212137b37489a0a59e35aedbc7`
- Source run: `43414239801` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:43414239801:1`

## 2026-11-14T14:30:02+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:43585778188:1 -->

Latest completed Action: failure at 2026-11-14T10:32:53Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/43585778188. Inspection: https://github.com/re8ch/service-backend/actions/runs/43605101081.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `31b85f7c48a6a5212137b37489a0a59e35aedbc7`
- Source run: `43585778188` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:43585778188:1`

## 2026-11-14T23:21:58+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:43651104834:1 -->

Latest completed Action: failure at 2026-11-14T23:06:51Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/43651104834. Inspection: https://github.com/re8ch/service-backend/actions/runs/43652818569.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `aadea7de9db78a490c84b33adfa551d8c9e74b94`
- Source run: `43651104834` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:43651104834:1`

## 2026-11-15T02:56:31+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:43651748416:1 -->

Latest completed Action: success at 2026-11-14T23:45:25Z; release evidence: Degraded. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/43651748416. Inspection: https://github.com/re8ch/service-backend/actions/runs/43670003670.
- networking-helm-among-clusters-hub-credential-broker sha256:60ce6f8501b07c4916ad3ac67bb78e8dbe5a6b2d12caf06ea9cc7e095c27113b healthy health=healthy
- networking-helm-cilium-kube-system sha256:a51c21b2c4c7c0a38011a6d72c5ce5974c35db41a074e31bb204f4f68357112c healthy health=healthy
- networking-native-re8ch-secretary sha256:17b524485e42d63ae13bdda3bdd58005298a9dc13458d8a23e1eb36b222304da healthy health=healthy
- networking-helm-among-clusters-hub-among-clusters sha256:aa7eb3439c39946699ed465c329ee8138d1f80bb7c3c2b179e4e916445ca85b6 healthy health=healthy
- networking-native-cert-manager sha256:ea0e655711dcde04bae6d2f6ffd4c7e0c95b1ec2bf52b4ed58f8874816a2f5fe healthy health=healthy
- networking-helm-among-clusters-agent-among-clusters sha256:6356bc4d04b941fc9a31cc236fd4a11c74edbb55e5f82e91c433590f26deddcd healthy health=healthy
- networking-native-kube-api sha256:fde00000739eefa5fc14b8e8964a360232804c8480bfa2455ec29a43b2068daa degraded health=degraded
- networking-native-ops sha256:0391a2f93bd3d3d2ec15add4a1f310d0f5eddc673cc71561f8b0da69b61126b2 healthy health=healthy
- networking-native-headlamp sha256:fdb2cb76426d85c2b7d30b8d312932a167640c40407b85314f126ecef3f6ffea healthy health=healthy
- networking-native-kube-system sha256:3dca01940b511e7db931b7a51355cc3f85d32dd18216af099972cf19bdc68b29 healthy health=healthy
- networking-helm-public-edge-manager-regional-routing sha256:2a773e4001255c92089c7ce7b40a1d6f83c9d21389ef11ff09de209c9732fb7a healthy health=healthy
- networking-helm-among-clusters-hub-kube-system sha256:4362be13ef96d9d0962b2edcaaa7c924d16ba7173fcefcc2d2532ca8336d6240 healthy health=healthy

- Source: `pillars-infra/network-gitops`
- State: `Degraded`
- Action: `Observe Only`
- Revision: `a9bd2e8f9b8f4e5be182773b9ac4a28e2e7cc700`
- Source run: `43651748416` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:43651748416:1`

## 2026-11-15T17:28:35+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:43706885806:1 -->

Latest completed Action: success at 2026-11-15T11:23:58Z; release evidence: Healthy. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/43706885806. Inspection: https://github.com/re8ch/service-backend/actions/runs/43741215068.
- networking-helm-among-clusters-hub-among-clusters sha256:aa7eb3439c39946699ed465c329ee8138d1f80bb7c3c2b179e4e916445ca85b6 healthy health=healthy
- networking-helm-among-clusters-agent-among-clusters sha256:6356bc4d04b941fc9a31cc236fd4a11c74edbb55e5f82e91c433590f26deddcd healthy health=healthy
- networking-helm-among-clusters-hub-kube-system sha256:4362be13ef96d9d0962b2edcaaa7c924d16ba7173fcefcc2d2532ca8336d6240 healthy health=healthy
- networking-helm-among-clusters-hub-credential-broker sha256:60ce6f8501b07c4916ad3ac67bb78e8dbe5a6b2d12caf06ea9cc7e095c27113b healthy health=healthy
- networking-native-kube-api sha256:fde00000739eefa5fc14b8e8964a360232804c8480bfa2455ec29a43b2068daa healthy health=healthy
- networking-native-cert-manager sha256:ea0e655711dcde04bae6d2f6ffd4c7e0c95b1ec2bf52b4ed58f8874816a2f5fe healthy health=healthy
- networking-helm-public-edge-manager-regional-routing sha256:2a773e4001255c92089c7ce7b40a1d6f83c9d21389ef11ff09de209c9732fb7a healthy health=healthy
- networking-native-ops sha256:0391a2f93bd3d3d2ec15add4a1f310d0f5eddc673cc71561f8b0da69b61126b2 healthy health=healthy
- networking-native-re8ch-secretary sha256:17b524485e42d63ae13bdda3bdd58005298a9dc13458d8a23e1eb36b222304da healthy health=healthy
- networking-native-kube-system sha256:3dca01940b511e7db931b7a51355cc3f85d32dd18216af099972cf19bdc68b29 healthy health=healthy
- networking-helm-cilium-kube-system sha256:a51c21b2c4c7c0a38011a6d72c5ce5974c35db41a074e31bb204f4f68357112c healthy health=healthy
- networking-native-headlamp sha256:fdb2cb76426d85c2b7d30b8d312932a167640c40407b85314f126ecef3f6ffea healthy health=healthy

- Source: `pillars-infra/network-gitops`
- State: `Healthy`
- Action: `Observe Only`
- Revision: `a9bd2e8f9b8f4e5be182773b9ac4a28e2e7cc700`
- Source run: `43706885806` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:43706885806:1`

## 2026-11-16T19:50:27+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:43858326892:1 -->

Latest completed Action: success at 2026-11-16T11:50:37Z; release evidence: Healthy. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/43858326892. Inspection: https://github.com/re8ch/service-backend/actions/runs/43943350155.
- networking-native-kube-api sha256:fde00000739eefa5fc14b8e8964a360232804c8480bfa2455ec29a43b2068daa healthy health=healthy
- networking-native-kube-system sha256:3dca01940b511e7db931b7a51355cc3f85d32dd18216af099972cf19bdc68b29 healthy health=healthy
- networking-native-cert-manager sha256:ea0e655711dcde04bae6d2f6ffd4c7e0c95b1ec2bf52b4ed58f8874816a2f5fe healthy health=healthy
- networking-helm-public-edge-manager-regional-routing sha256:2a773e4001255c92089c7ce7b40a1d6f83c9d21389ef11ff09de209c9732fb7a healthy health=healthy
- networking-helm-among-clusters-hub-kube-system sha256:4362be13ef96d9d0962b2edcaaa7c924d16ba7173fcefcc2d2532ca8336d6240 healthy health=healthy
- networking-helm-among-clusters-agent-among-clusters sha256:6356bc4d04b941fc9a31cc236fd4a11c74edbb55e5f82e91c433590f26deddcd healthy health=healthy
- networking-helm-among-clusters-hub-credential-broker sha256:60ce6f8501b07c4916ad3ac67bb78e8dbe5a6b2d12caf06ea9cc7e095c27113b healthy health=healthy
- networking-helm-cilium-kube-system sha256:a51c21b2c4c7c0a38011a6d72c5ce5974c35db41a074e31bb204f4f68357112c healthy health=healthy
- networking-helm-among-clusters-hub-among-clusters sha256:aa7eb3439c39946699ed465c329ee8138d1f80bb7c3c2b179e4e916445ca85b6 healthy health=healthy
- networking-native-headlamp sha256:fdb2cb76426d85c2b7d30b8d312932a167640c40407b85314f126ecef3f6ffea healthy health=healthy
- networking-native-re8ch-secretary sha256:17b524485e42d63ae13bdda3bdd58005298a9dc13458d8a23e1eb36b222304da healthy health=healthy
- networking-native-ops sha256:0391a2f93bd3d3d2ec15add4a1f310d0f5eddc673cc71561f8b0da69b61126b2 healthy health=healthy

- Source: `pillars-infra/network-gitops`
- State: `Healthy`
- Action: `Observe Only`
- Revision: `a9bd2e8f9b8f4e5be182773b9ac4a28e2e7cc700`
- Source run: `43858326892` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:43858326892:1`

## 2026-11-17T19:56:29+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:44078672158:1 -->

Latest completed Action: failure at 2026-11-17T12:17:25Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/44078672158. Inspection: https://github.com/re8ch/service-backend/actions/runs/44163840184.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `b04c2ae0a9455397b0d2f70ecca2f6f456c24c10`
- Source run: `44078672158` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:44078672158:1`

## 2026-11-18T19:10:27+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:44298190788:1 -->

Latest completed Action: success at 2026-11-18T12:10:28Z; release evidence: Healthy. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/44298190788. Inspection: https://github.com/re8ch/service-backend/actions/runs/44377504939.
- networking-native-cert-manager sha256:ea0e655711dcde04bae6d2f6ffd4c7e0c95b1ec2bf52b4ed58f8874816a2f5fe healthy health=healthy
- networking-native-headlamp sha256:fdb2cb76426d85c2b7d30b8d312932a167640c40407b85314f126ecef3f6ffea healthy health=healthy
- networking-helm-among-clusters-hub-credential-broker sha256:60ce6f8501b07c4916ad3ac67bb78e8dbe5a6b2d12caf06ea9cc7e095c27113b healthy health=healthy
- networking-helm-among-clusters-hub-among-clusters sha256:aa7eb3439c39946699ed465c329ee8138d1f80bb7c3c2b179e4e916445ca85b6 healthy health=healthy
- networking-helm-among-clusters-agent-among-clusters sha256:6356bc4d04b941fc9a31cc236fd4a11c74edbb55e5f82e91c433590f26deddcd healthy health=healthy
- networking-native-kube-api sha256:fde00000739eefa5fc14b8e8964a360232804c8480bfa2455ec29a43b2068daa healthy health=healthy
- networking-helm-among-clusters-hub-kube-system sha256:4362be13ef96d9d0962b2edcaaa7c924d16ba7173fcefcc2d2532ca8336d6240 healthy health=healthy
- networking-helm-cilium-kube-system sha256:a51c21b2c4c7c0a38011a6d72c5ce5974c35db41a074e31bb204f4f68357112c healthy health=healthy
- networking-helm-public-edge-manager-regional-routing sha256:2a773e4001255c92089c7ce7b40a1d6f83c9d21389ef11ff09de209c9732fb7a healthy health=healthy
- networking-native-re8ch-secretary sha256:17b524485e42d63ae13bdda3bdd58005298a9dc13458d8a23e1eb36b222304da healthy health=healthy
- networking-native-kube-system sha256:3dca01940b511e7db931b7a51355cc3f85d32dd18216af099972cf19bdc68b29 healthy health=healthy
- networking-native-ops sha256:0391a2f93bd3d3d2ec15add4a1f310d0f5eddc673cc71561f8b0da69b61126b2 healthy health=healthy

- Source: `pillars-infra/network-gitops`
- State: `Healthy`
- Action: `Observe Only`
- Revision: `b04c2ae0a9455397b0d2f70ecca2f6f456c24c10`
- Source run: `44298190788` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:44298190788:1`

## 2026-11-19T01:19:03+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:44429872465:1 -->

Latest completed Action: success at 2026-11-19T00:50:16Z; release evidence: Healthy. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/44429872465. Inspection: https://github.com/re8ch/service-backend/actions/runs/44435859504.
- networking-helm-among-clusters-hub-credential-broker sha256:60ce6f8501b07c4916ad3ac67bb78e8dbe5a6b2d12caf06ea9cc7e095c27113b healthy health=healthy
- networking-native-headlamp sha256:fdb2cb76426d85c2b7d30b8d312932a167640c40407b85314f126ecef3f6ffea healthy health=healthy
- networking-helm-public-edge-manager-regional-routing sha256:2a773e4001255c92089c7ce7b40a1d6f83c9d21389ef11ff09de209c9732fb7a healthy health=healthy
- networking-native-cert-manager sha256:ea0e655711dcde04bae6d2f6ffd4c7e0c95b1ec2bf52b4ed58f8874816a2f5fe healthy health=healthy
- networking-native-kube-api sha256:fde00000739eefa5fc14b8e8964a360232804c8480bfa2455ec29a43b2068daa healthy health=healthy
- networking-native-kube-system sha256:3dca01940b511e7db931b7a51355cc3f85d32dd18216af099972cf19bdc68b29 healthy health=healthy
- networking-helm-among-clusters-agent-among-clusters sha256:6356bc4d04b941fc9a31cc236fd4a11c74edbb55e5f82e91c433590f26deddcd healthy health=healthy
- networking-helm-cilium-kube-system sha256:a51c21b2c4c7c0a38011a6d72c5ce5974c35db41a074e31bb204f4f68357112c healthy health=healthy
- networking-native-re8ch-secretary sha256:17b524485e42d63ae13bdda3bdd58005298a9dc13458d8a23e1eb36b222304da healthy health=healthy
- networking-helm-among-clusters-hub-kube-system sha256:4362be13ef96d9d0962b2edcaaa7c924d16ba7173fcefcc2d2532ca8336d6240 healthy health=healthy
- networking-helm-among-clusters-hub-among-clusters sha256:aa7eb3439c39946699ed465c329ee8138d1f80bb7c3c2b179e4e916445ca85b6 healthy health=healthy
- networking-native-ops sha256:0391a2f93bd3d3d2ec15add4a1f310d0f5eddc673cc71561f8b0da69b61126b2 healthy health=healthy

- Source: `pillars-infra/network-gitops`
- State: `Healthy`
- Action: `Observe Only`
- Revision: `206d03b577ba43c2ccf67d0911c57456358d72ed`
- Source run: `44429872465` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:44429872465:1`

## 2026-11-19T18:13:05+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:44517727972:1 -->

Latest completed Action: failure at 2026-11-19T12:11:43Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/44517727972. Inspection: https://github.com/re8ch/service-backend/actions/runs/44585275193.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `206d03b577ba43c2ccf67d0911c57456358d72ed`
- Source run: `44517727972` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:44517727972:1`

## 2026-11-20T00:44:08+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:44637978940:1 -->

Latest completed Action: success at 2026-11-19T23:57:54Z; release evidence: Degraded. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/44637978940. Inspection: https://github.com/re8ch/service-backend/actions/runs/44648043097.
- networking-helm-among-clusters-agent-among-clusters sha256:6356bc4d04b941fc9a31cc236fd4a11c74edbb55e5f82e91c433590f26deddcd healthy health=healthy
- networking-helm-among-clusters-hub-kube-system sha256:4362be13ef96d9d0962b2edcaaa7c924d16ba7173fcefcc2d2532ca8336d6240 healthy health=healthy
- networking-native-egress-fabric sha256:4c01ed7185e4109eb55e3857e058bae4101f37f23a8edd4cc56e8b157054b8a9 degraded health=degraded
- networking-helm-among-clusters-hub-among-clusters sha256:aa7eb3439c39946699ed465c329ee8138d1f80bb7c3c2b179e4e916445ca85b6 healthy health=healthy
- networking-native-headlamp sha256:fdb2cb76426d85c2b7d30b8d312932a167640c40407b85314f126ecef3f6ffea healthy health=healthy
- networking-helm-cilium-kube-system sha256:a51c21b2c4c7c0a38011a6d72c5ce5974c35db41a074e31bb204f4f68357112c healthy health=healthy
- networking-helm-public-edge-manager-regional-routing sha256:2a773e4001255c92089c7ce7b40a1d6f83c9d21389ef11ff09de209c9732fb7a healthy health=healthy
- networking-native-kube-api sha256:fde00000739eefa5fc14b8e8964a360232804c8480bfa2455ec29a43b2068daa healthy health=healthy
- networking-helm-among-clusters-hub-credential-broker sha256:60ce6f8501b07c4916ad3ac67bb78e8dbe5a6b2d12caf06ea9cc7e095c27113b healthy health=healthy
- networking-native-kube-system sha256:3dca01940b511e7db931b7a51355cc3f85d32dd18216af099972cf19bdc68b29 healthy health=healthy
- networking-native-cert-manager sha256:ea0e655711dcde04bae6d2f6ffd4c7e0c95b1ec2bf52b4ed58f8874816a2f5fe healthy health=healthy
- networking-native-ops sha256:0391a2f93bd3d3d2ec15add4a1f310d0f5eddc673cc71561f8b0da69b61126b2 healthy health=healthy
- networking-native-re8ch-secretary sha256:17b524485e42d63ae13bdda3bdd58005298a9dc13458d8a23e1eb36b222304da healthy health=healthy

- Source: `pillars-infra/network-gitops`
- State: `Degraded`
- Action: `Observe Only`
- Revision: `970a43edece001d867ba39c2106c26cee41d4fb0`
- Source run: `44637978940` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:44637978940:1`

## 2026-11-20T07:50:50+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:44687310158:1 -->

Latest completed Action: failure at 2026-11-20T06:51:02Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/44687310158. Inspection: https://github.com/re8ch/service-backend/actions/runs/44697869971.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `bf87255ccc99a8da5bbf6ea7f77eb80e31945fb6`
- Source run: `44687310158` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:44687310158:1`

## 2026-11-20T16:32:51+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:44757037566:1 -->

Latest completed Action: failure at 2026-11-20T15:55:05Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/44757037566. Inspection: https://github.com/re8ch/service-backend/actions/runs/44774269992.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `e571c1cb126b25e56c9a899a780c519cc1b21419`
- Source run: `44757037566` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:44757037566:1`

## 2026-11-21T03:35:28+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:44854909449:1 -->

Latest completed Action: failure at 2026-11-21T03:03:03Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/44854909449. Inspection: https://github.com/re8ch/service-backend/actions/runs/44861847742.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `177b19f8ab49bed38b3216e95194ab08cc897da1`
- Source run: `44854909449` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:44854909449:1`

## 2026-11-21T11:46:09+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:44898379478:1 -->

Latest completed Action: cancelled at 2026-11-21T11:33:37Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/44898379478. Inspection: https://github.com/re8ch/service-backend/actions/runs/44900607477.

- Source: `pillars-infra/network-gitops`
- State: `Unknown`
- Action: `Observe Only`
- Revision: `bd199a8ee47f8ab01de831fa6121a9bfe0f83c21`
- Source run: `44898379478` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:44898379478:1`

## 2026-11-21T18:18:11+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:44933509747:1 -->

Latest completed Action: failure at 2026-11-21T18:17:53Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/44933509747. Inspection: https://github.com/re8ch/service-backend/actions/runs/44934692400.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `cfc469bc52d3e51a1d103046e2d85309aa2493ec`
- Source run: `44933509747` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:44933509747:1`

## 2026-11-21T23:29:41+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:44957648764:1 -->

Latest completed Action: failure at 2026-11-21T23:06:57Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/44957648764. Inspection: https://github.com/re8ch/service-backend/actions/runs/44961975665.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `38ca8f50ad25706bffe40aa38b114f37d4279344`
- Source run: `44957648764` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:44957648764:1`

## 2026-11-22T11:57:56+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:45017706863:1 -->

Latest completed Action: failure at 2026-11-22T11:55:19Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/45017706863. Inspection: https://github.com/re8ch/service-backend/actions/runs/45019790855.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `38ca8f50ad25706bffe40aa38b114f37d4279344`
- Source run: `45017706863` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:45017706863:1`

## 2026-11-22T19:30:28+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:45044707360:1 -->

Latest completed Action: failure at 2026-11-22T17:03:40Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/45044707360. Inspection: https://github.com/re8ch/service-backend/actions/runs/45061046336.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `dcf6734dda28722aef220668f64d249ac0895d95`
- Source run: `45044707360` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:45044707360:1`

## 2026-11-23T00:28:30+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:45086148712:1 -->

Latest completed Action: failure at 2026-11-23T00:12:01Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/45086148712. Inspection: https://github.com/re8ch/service-backend/actions/runs/45088907085.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `25fd619fe28cdce5c32a0b8baac1cd987d3fd92c`
- Source run: `45086148712` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:45086148712:1`

## 2026-11-23T08:10:26+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:45132442847:1 -->

Latest completed Action: cancelled at 2026-11-23T07:40:11Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/45132442847. Inspection: https://github.com/re8ch/service-backend/actions/runs/45136378751.

- Source: `pillars-infra/network-gitops`
- State: `Unknown`
- Action: `Observe Only`
- Revision: `f34ca69f453ecec62b81cf050a70bcc57f1414fe`
- Source run: `45132442847` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:45132442847:1`

## 2026-11-23T20:23:45+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:45213246868:1 -->

Latest completed Action: failure at 2026-11-23T16:38:03Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/45213246868. Inspection: https://github.com/re8ch/service-backend/actions/runs/45258738636.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `3852073d936a04d8677eb1edf074dab0d809e3b7`
- Source run: `45213246868` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:45213246868:1`

## 2026-11-24T04:58:03+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:45304697538:1 -->

Latest completed Action: failure at 2026-11-24T01:54:23Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/45304697538. Inspection: https://github.com/re8ch/service-backend/actions/runs/45329915706.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `73ac7cc4c43e85c7b03d32567d6423b8084b2a89`
- Source run: `45304697538` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:45304697538:1`

## 2026-11-24T15:46:48+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:45418043905:1 -->

Latest completed Action: failure at 2026-11-24T14:48:15Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/45418043905. Inspection: https://github.com/re8ch/service-backend/actions/runs/45429266893.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `c7a6d8b4ca6985586de01b09302de92baf0614b6`
- Source run: `45418043905` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:45418043905:1`

## 2026-11-25T00:11:25+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:45500285766:1 -->

Latest completed Action: failure at 2026-11-24T22:22:57Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/45500285766. Inspection: https://github.com/re8ch/service-backend/actions/runs/45516016382.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `f1f5db5fa8b443fbc7a202d76ca4fcdf90ff5c10`
- Source run: `45500285766` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:45500285766:1`

## 2026-11-25T08:53:20+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:45571805265:1 -->

Latest completed Action: cancelled at 2026-11-25T08:23:17Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/45571805265. Inspection: https://github.com/re8ch/service-backend/actions/runs/45580129492.

- Source: `pillars-infra/network-gitops`
- State: `Unknown`
- Action: `Observe Only`
- Revision: `94e60d2101b40d80b5cac81bdb1f1441d0fca3c7`
- Source run: `45571805265` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:45571805265:1`

## 2026-11-25T19:10:54+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:45655793235:1 -->

Latest completed Action: cancelled at 2026-11-25T16:43:09Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/45655793235. Inspection: https://github.com/re8ch/service-backend/actions/runs/45682480984.

- Source: `pillars-infra/network-gitops`
- State: `Unknown`
- Action: `Observe Only`
- Revision: `68b806e9cb432f5c185db8ef87f56527c4fedd38`
- Source run: `45655793235` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:45655793235:1`

## 2026-11-26T20:19:47+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:45822221075:1 -->

Latest completed Action: failure at 2026-11-26T13:19:52Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/45822221075. Inspection: https://github.com/re8ch/service-backend/actions/runs/45890127520.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `956ddac8be054d1abb3b1b292eb5529210e42f5b`
- Source run: `45822221075` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:45822221075:1`

## 2026-11-27T21:10:12+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:46048202641:1 -->

Latest completed Action: cancelled at 2026-11-27T18:21:34Z; release evidence: Degraded. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/46048202641. Inspection: https://github.com/re8ch/service-backend/actions/runs/46068421246.
- networking-helm-advanced-fabric-kube-system sha256:3384d3e2a0c8bbaaddc148193d6b7974a04c2e066c682a000c5e7fa6cfd76a64 degraded health=degraded

- Source: `pillars-infra/network-gitops`
- State: `Degraded`
- Action: `Observe Only`
- Revision: `c50f3e8c6921fcad568833625522185ffec54604`
- Source run: `46048202641` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:46048202641:1`

## 2026-11-28T03:23:10+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:46082149788:1 -->

Latest completed Action: cancelled at 2026-11-27T23:43:27Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/46082149788. Inspection: https://github.com/re8ch/service-backend/actions/runs/46102537615.

- Source: `pillars-infra/network-gitops`
- State: `Unknown`
- Action: `Observe Only`
- Revision: `b309a76aec99026f1da7a14fc8575c4f0a8a1950`
- Source run: `46082149788` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:46082149788:1`

## 2026-11-28T20:22:57+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:46178581509:1 -->

Latest completed Action: cancelled at 2026-11-28T18:59:13Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/46178581509. Inspection: https://github.com/re8ch/service-backend/actions/runs/46186044195.

- Source: `pillars-infra/network-gitops`
- State: `Unknown`
- Action: `Observe Only`
- Revision: `8821a509ffbd44304cd855836e8def75b1fb2a12`
- Source run: `46178581509` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:46178581509:1`

## 2026-11-29T18:16:18+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:46260157338:1 -->

Latest completed Action: failure at 2026-11-29T12:38:15Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/46260157338. Inspection: https://github.com/re8ch/service-backend/actions/runs/46294181472.

- Source: `pillars-infra/network-gitops`
- State: `Failed`
- Action: `Observe Only`
- Revision: `a9422cdfe9f59aa3c8993118a997d9e0414fe9c5`
- Source run: `46260157338` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:46260157338:1`

## 2026-11-30T00:31:09+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:46328350472:1 -->

Latest completed Action: cancelled at 2026-11-30T00:27:23Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/46328350472. Inspection: https://github.com/re8ch/service-backend/actions/runs/46329311291.

- Source: `pillars-infra/network-gitops`
- State: `Unknown`
- Action: `Observe Only`
- Revision: `5f2f7e8d316b9496462bf76086fccb87b9df20d2`
- Source run: `46328350472` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:46328350472:1`

## 2026-11-30T08:58:29+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:46383778230:1 -->

Latest completed Action: cancelled at 2026-11-30T08:41:21Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/46383778230. Inspection: https://github.com/re8ch/service-backend/actions/runs/46386176051.

- Source: `pillars-infra/network-gitops`
- State: `Unknown`
- Action: `Observe Only`
- Revision: `4e5f0903482733c83a7c9512c6bbae0815ae6a6a`
- Source run: `46383778230` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:46383778230:1`

## 2026-11-30T22:26:39+00:00 · pillars-infra/network-gitops

<!-- reconcile:pillars-infra/network-gitops:46511645592:1 -->

Latest completed Action: cancelled at 2026-11-30T21:01:54Z; release readback unavailable. Evidence: https://github.com/pillars-infra/network-gitops/actions/runs/46511645592. Inspection: https://github.com/re8ch/service-backend/actions/runs/46527003706.

- Source: `pillars-infra/network-gitops`
- State: `Unknown`
- Action: `Observe Only`
- Revision: `1dbefe0248b0295049d79c43955dc501caa266e2`
- Source run: `46511645592` (attempt 1)
- Dedupe key: `pillars-infra/network-gitops:46511645592:1`

