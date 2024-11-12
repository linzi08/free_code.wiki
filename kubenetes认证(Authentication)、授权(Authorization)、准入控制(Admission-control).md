# 简介：
Kubernetes集群的访问权限控制由API Server负责，API Server的访问权限控制由身份验证(Authentication)、授权(Authorization)和准入控制（Admission control）三个步骤组成，这个三个步骤是按序进行的.

# 认证
**Authentication**：即身份验证，这个环节它面对的输入是整个http request，它负责对来自client的请求进行身份校验，支持的方法包括：client证书验证（https双向验证）、basic auth、普通token以及jwt token(用于serviceaccount)。APIServer启动时，可以指定一种Authentication方法，也可以指定多种方法。如果指定了多种方法，那么APIServer将会逐个使用这些方法对客户端请求进行验证，只要请求数据通过其中一种方法的验证，APIServer就会认为Authentication成功；在较新版本kubeadm引导启动的k8s集群的apiserver初始配置中，默认支持client证书验证和serviceaccount两种身份验证方式。在这个环节，apiserver会通过client证书或http header中的字段(比如serviceaccount的jwt token)来识别出请求的“用户身份”，包括”user”、”group”等，这些信息将在后面的authorization环节用到。

主要的认证方式： 证书认证、Token认证、基本认证、OAuth2认证。

1. 证书认证
证书认证是k8s中最为常见的认证方式，它是基于非对称加密方式，使用公钥和私钥进行认证的。
认证配置：
yaml文件：
```
kubectl config set-credentials user --client-certificate=user.crt --client-key=user.key
kubectl config set-context user-context --cluster=kubernetes --namespace=default --user=user
kubectl config use-context user-context
```
2. Token认证
Token认证方式是通过Token来进行认证的，Token是一串字符，用于代表一个特定的用户。生成方式如：echo -n "username:password" |base64
认证配置：
yaml文件：
```
kubectl config set-credentials user --token=your-token
kubectl config set-context user-context --cluster=kubernetes --namespace=default --user=user
kubectl config use-context user-context
```
3. 基本认证
是通过用户名和密码进行认证，需要将用户名和密码存储在k8s配置文件中。配置用户名和密码：kubectl config set-credentials user --username=user --password=passwd
认证配置：
yaml文件：
```
kubectl config set-context user-context --cluster=kubernetes --namespace=default --user=user
kubectl config use-context user-context
```
4. OAuth2认证
OAuth2认证方式是通过OAuth2协议进行认证，需要在k8s中配置OAuth2的认证组件。
配置OAuth2认证组件配置yaml：
```
apiVersion:v1
kind:Secret
metadata:
name:oauth2-secret
data:
  clientId:xxx
  clientSecret:xxx
```
配置k8s集群OAuth2认证yaml:
```
kubectl create -f oauth2-secret.yaml
kubectl config set-credentials user --auth-provider=oauth2 --auth-provider-arg=client-id=xxx --auth-provider-arg=client-secret=xxx
kubectl config set-context user-context --cluster=kubernetes --namespace=default --user=user
kubectl config use-context user-context
```

**Authorization**：授权。这个环节面对的输入是http request context中的各种属性，包括：user、group、request path（比如：/api/v1、/healthz、/version等）、request verb(比如：get、list、create等)。APIServer会将这些属性值与事先配置好的访问策略(access policy）相比较。APIServer支持多种authorization mode，包括[Node](https://kubernetes.io/docs/reference/access-authn-authz/node/)、[RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)、Webhook等。APIServer启动时，可以指定一种authorization mode，也可以指定多种authorization mode，如果是后者，只要Request通过了其中一种mode的授权，那么该环节的最终结果就是授权成功。在较新版本kubeadm引导启动的k8s集群的apiserver初始配置中，authorization-mode的默认配置是”Node,RBAC”。Node授权器主要用于各个node上的kubelet访问apiserver时使用的，其他一般均由RBAC授权器来授权。

# 认证