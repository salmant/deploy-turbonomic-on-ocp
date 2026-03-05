# Deploy IBM Turbonomic on OpenShift

This repository provides step-by-step instructions for deploying the Turbonomic platform on a Red Hat OpenShift cluster.


## Step 1: Create the namespace

Create the `turbonomic` namespace, where the Turbonomic instance will be deployed.

```
$ oc create -f namespace.yaml
```


## Step 2: Deploy the Turbonomic Operator

From the Openshift Console, go to `OperatorHub`, select the `turbonomic` project you just created from step 1, and search for `turbonomic`. Select the `non-community`, `non-marketplace` option. Proceed with the installation of the default configuration in the project. You should now see the operator installed and running in the `turbonomic` project.

![turbonomic_platform_operator](images/turbonomic_platform_operator.png)

The Operator can also be easily installed through the CLI

Create the Custom Resource Definition (CRD) for all the necessary resources. For Kubernetes version `1.22` and higher, run the following command:

```
$ oc create -f charts.helm.k8s.io_xls.yaml
```

If your cluster is on earlier version of Kubernetes, you need to run below command to create the CRD:

```
$ oc create -f charts_v1alpha1_xl_crd.yaml
```

Now create the credentials and deploy the operator. These resources are namespace-scoped and you only need to be the admin of the `turbonomic` namespace.

Create the operator service account.

```
$ oc create -f service_account.yaml -n turbonomic
```

Create the cluster role.

```
$ oc create -f cluster_role.yaml -n turbonomic
```

Create the cluster role binding

```
$ oc create -f cluster_role_binding.yaml -n turbonomic
```

Launch the Turbonomic Operator by running this command

```
$ oc create -f operator.yaml -n turbonomic
```

Wait for the operator to become available (`status = running`, with the `ready` column indicating `1/1`). Check the status by using the following command

```
$ oc get pods -n turbonomic
```


# Step 3: Set the security context

Grant the `turbonomic` service account access to `anyuid`.

```
$ oc adm policy add-scc-to-group anyuid system:serviceaccounts:turbonomic
```


# Step 4: Create the Turbonomic instance

Deploy an instance of Turbonomic.

```
$ oc create -f charts_v1alpha1_xl_cr.yaml -n turbonomic
```

Wait for few minutes for all the pods to come into `ready` state. 


# Step 5: Access the Turbonomic Console

Capture the Turbonomic console URL.

```
$ oc get route -n turbonomic
```

Now go to your browser and access the route for the api over https. When prompted, create your administrator password and add your license.


## Contact

If you have any question, please send an email to `Salman.Taherizadeh@gmail.com`.

