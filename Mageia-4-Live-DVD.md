To install regular packages on the live DVD:
* Launch `rpmdrake`
* Go to: Options -> Software media manager
* Click "Add"

For ParaView:
* `urpmi openmpi`
* `urpmi openssh-server`

Authorize ssh connection to the live Distrib:
* Configure firewall with command: `drakfirewall`
* Add ports needed for apps (example: ParaView)
* Or totally disable firewall to avoid problems
