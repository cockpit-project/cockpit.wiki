Filtering Cluster Display

### Notes

 * Filtering by Namespace or Project, Kubernetes labels, and Resource Text fields
 * Project is an Openshift specific concept. A Project is a Namespace. Not all Namespaces are projects.

... only Namespace/Project selector workflows/designs present so far ...

### Stories

**Phillip J. Fry** leads IT at a moderately sized firm. His company has a modest data center, and has deployed Atomic with Kubernetes as a way of scheduling containers in the data center.

Phillip has deployed many applications to Kubernetes, and wants to zero in on one in particular, removing the others from the dashboard, container, and object listing views.

**Amy Wong** is an project admin on an Openshift project.

Amy doesn't have access to the entire Openshift cluster. She needs to filter on the Project she has access to, before Openshift will grant access to see the various resources and perform administrative actions.

### Workflows

 * Phillip sees the entire cluster displayed on the dashboard
 * He clicks the 'All Namespaces' filter, and sees the 'popplerio' namespace in the drop down.
 * That's the application he's interested in, he clicks it.
 * The screen refreshes and displays just that namespace.
 * The namespace filter dropdown button displays the namespace name.

Amy

 * The cluster dashboard tells Amy that she doesn't have access.
 * She clicks the 'All Projects' filter, and chooses her team's project: 'Example'
 * The screen refreshes and displays just that project.

### Wireframes

[![](https://raw.githubusercontent.com/cockpit-project/cockpit-design/ef3d9849cf7417ae4671d98c125adc7261c069c1/kubernetes/filtering.png)](https://raw.githubusercontent.com/cockpit-project/cockpit-design/ef3d9849cf7417ae4671d98c125adc7261c069c1/kubernetes/filtering.png)

### Implementation Notes and Technical Limitations

 * Namespace filtering is also an efficiency measure
   * Hence we actively discard all data that is not in the Namespace from the Kubernetes javascript client.
 * URL design:
   * /cluster/*view*?namespace=example&selection=uid1,uid2&label:name=value&label:name2=value2&options=only

### Prior Art

**Openshift Web Console**

![screenshot from 2015-08-26 11-04-55](https://cloud.githubusercontent.com/assets/795070/9489575/55485e6c-4be2-11e5-8d0b-debedebbe5a6.png)
![screenshot from 2015-08-26 11-04-58](https://cloud.githubusercontent.com/assets/795070/9489576/5549a240-4be2-11e5-9e19-b10651fdac64.png)

Kubernetes UX discussion: https://github.com/GoogleCloudPlatform/kubernetes/issues/10626

### Feedback

Please give feedback on the above! This is the place where those not working on the feature can provide insight, questions, limitations, notes etc.
 * ... (sign name)
