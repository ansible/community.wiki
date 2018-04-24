Status: **DRAFT**

*This is an uncommitted roadmap for 2.6* 

Feedback welcome in `#ansible-network` on Freenode

For work that is happening outside of the ansible/ansible repo please see [[Network:Core-roadmap-Future]]

## Follow the our progress

[GitHub Project](https://github.com/ansible/ansible/projects/10)

Note: To see which cards in our project pertain to a specific roadmap item, use the filter cards feature and filter using the keyword associated with each roadmap item e.g. [NET_CONF].

## Connection plugins: eapi & nxapi [[EAPI_NXAPI_PLUG]](https://github.com/ansible/ansible/projects/10?card_filter_query=%5BEAPI_NXAPI_PLUG%5D)

For more information see https://github.com/ansible/proposals/issues/103

## Grpc connection plugin [[GRPC_PLUG]](https://github.com/ansible/ansible/projects/10?card_filter_query=%5BGRPC_PLUG%5D)
Add `grpc` connection plugin to that enables connecting to grpc enabled remote host.

## netconf modules:  netconf_rpc, netconf_get, netconf_config [[NET_CONF]](https://github.com/ansible/ansible/projects/10?card_filter_query=%5BNET_CONF%5D)
Add generic Netconf modules to talk to the Netconf enabled remote host. 
* netconf_get: Fetch configuration and operational state data from remote Netconf enabled device.
* netconf_rpc: Execute generic Netconf RPC that is defined by Netconf standard as well as propriety RPC based on the Netconf capabilities supported by the remote host. 
* netconf_config: Edit configuration using Netconf based on RPC defined in Netconf standard on remote Netconf enabled device.

For more details refer https://github.com/ansible/proposals/issues/104

## cli modules: cli_command, cli_config [[CLI_MOD]](https://github.com/ansible/ansible/projects/10?card_filter_query=%5BCLI_MOD%5D)
Add generic modules that allow to send arbitrary configs and commands to devices by using network_cli connection.

## Refactor persistent connections to handle using config manager and options instead of play_context [[PER_CONN]](https://github.com/ansible/ansible/projects/10?card_filter_query=%5BPER_CONN%5D)
Refactor persistent connections to handle options by using config manager instead of pulling from play_context.

## File fetch and put modules for network: network_get, network_put [[FILE_FETCH]](https://github.com/ansible/ansible/projects/10?card_filter_query=%5BFILE_FETCH%5D)

Generic module to copy configuration files between network device and ansible controller node using scp/sftp over network_cli connection. Config file can be kept at ansible searchable path and can have ansible vars as per jinja2 template. 
 
## Configuration caching [[CONF_CACHE]](https://github.com/ansible/ansible/projects/10?card_filter_query=%5BCONF_CACHE%5D)

## Documentation [[DOCS]](https://github.com/ansible/ansible/projects/24)