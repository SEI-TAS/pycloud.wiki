# KD-Cloudlet (KVM-based Discoverable Cloudlets)
# pycloud (Cloudlet Server)

Cloudlets are discoverable, generic, stateless servers located in single-hop proximity of mobile devices, that can operate in disconnected mode and are virtual-machine (VM) based to promote flexibility, mobility, scalability, and elasticity. In our implementation of cloudlets, applications are statically partitioned into a very thin client that runs on the mobile device and a computation-intensive Server that runs inside a Service VM. Read more about cloudlets at [http://sei.cmu.edu/mobilecomputing/research/tactical-cloudlets/](http://sei.cmu.edu/mobilecomputing/research/tactical-cloudlets/).

KD-Cloudlet comprises a total of 7 GitHub projects:
- [pycloud](https://github.com/SEI-AMS/pycloud) (Cloudlet Server)
- cloudlet-client (Cloudlet Client)
- client-lib
- client-lib-android
- slf-4j-android-logger
- speech-server (Speech Recognition Server for testing based on [Sphinx](http://cmusphinx.sourceforge.net/))
- speech-client (Speech Recognition Client for testing)
