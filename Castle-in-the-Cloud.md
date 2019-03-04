# Summary

The Castle-in-the-Cloud (or maybe Cyberspace Station) implements [Sovereignty-as-a-Service](https://blog.keys.casa/casa-is-sovereignty-as-a-service/), a virtual fortress to secure your passwords, private keys and personal information. As such your Castle will be home to your virtual identities (Agents) and it will be possible to mediate all your online interactions through your Agents in order to secure your identities and personal information.

# Architecture

![Castle in the Cloud](https://i.imgur.com/ijc9V68.png)

Technically the Castle is a suite of integrated services that run in [Docker containers](https://www.docker.com/) on a server, typically a [VPS](https://en.wikipedia.org/wiki/Virtual_private_server) but it can be self-hosted for additional security.

## ControlCenter

The ControlCenter is a service that manages all the other containers in the Castle. It is the first and only one that needs to be installed in a Docker instance. On startup it will download and run the rest of the containers in the suite.
In order to be able to manage other containers running in the same host the ControlCenter must be launched in a special mode (specifically a shared socket as described in this [Docker-in-Docker article](https://jpetazzo.github.io/2015/09/03/do-not-use-docker-in-docker-for-ci/)).

The UI will present similar to a smart-phone with a desktop of icons for each service installed and the ability to install, manage and configure services like apps on a phone.

## GateKeeper

The GateKeeper is a reverse proxy service that mediates all external access to the other services running in the Castle. All requests for information or control of anything running in the Castle is authenticated, authorized, validated, routed and logged by the GateKeeper ensuring a specified trade-off between [security and usability](TBD).

A typical implementation of the GateKeeper will run an instance of [nginx](https://www.nginx.com/), a high-performance load-balancer, web-server, and reverse-proxy. The GateKeeper may include an instance of [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) if the Castle is running on a [Kubernetes](https://kubernetes.io/) cluster.

## KeyMaster



# Related Projects

* [Open Index Protocol](https://oip.wiki/Main_Page)
* [Solid](https://solid.inrupt.com/)
* Casa "Keep your digital castle secure"
