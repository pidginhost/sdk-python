# pidginhost_sdk.CloudApi

All URIs are relative to *https://www.pidginhost.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cloud_buckets_create**](CloudApi.md#cloud_buckets_create) | **POST** /api/cloud/buckets/ | 
[**cloud_buckets_credentials_reveal_create**](CloudApi.md#cloud_buckets_credentials_reveal_create) | **POST** /api/cloud/buckets/{id}/credentials/reveal/ | 
[**cloud_buckets_credentials_rotate_create**](CloudApi.md#cloud_buckets_credentials_rotate_create) | **POST** /api/cloud/buckets/{id}/credentials/rotate/ | 
[**cloud_buckets_destroy**](CloudApi.md#cloud_buckets_destroy) | **DELETE** /api/cloud/buckets/{id}/ | 
[**cloud_buckets_destroy_protection_create**](CloudApi.md#cloud_buckets_destroy_protection_create) | **POST** /api/cloud/buckets/{id}/destroy-protection/ | 
[**cloud_buckets_list**](CloudApi.md#cloud_buckets_list) | **GET** /api/cloud/buckets/ | 
[**cloud_buckets_resize_create**](CloudApi.md#cloud_buckets_resize_create) | **POST** /api/cloud/buckets/{id}/resize/ | 
[**cloud_buckets_retrieve**](CloudApi.md#cloud_buckets_retrieve) | **GET** /api/cloud/buckets/{id}/ | 
[**cloud_buckets_retry_provision_create**](CloudApi.md#cloud_buckets_retry_provision_create) | **POST** /api/cloud/buckets/{id}/retry-provision/ | 
[**cloud_buckets_visibility_create**](CloudApi.md#cloud_buckets_visibility_create) | **POST** /api/cloud/buckets/{id}/visibility/ | 
[**cloud_firewall_rules_set_create**](CloudApi.md#cloud_firewall_rules_set_create) | **POST** /api/cloud/firewall-rules-set/ | 
[**cloud_firewall_rules_set_destroy**](CloudApi.md#cloud_firewall_rules_set_destroy) | **DELETE** /api/cloud/firewall-rules-set/{id}/ | 
[**cloud_firewall_rules_set_list**](CloudApi.md#cloud_firewall_rules_set_list) | **GET** /api/cloud/firewall-rules-set/ | 
[**cloud_firewall_rules_set_partial_update**](CloudApi.md#cloud_firewall_rules_set_partial_update) | **PATCH** /api/cloud/firewall-rules-set/{id}/ | 
[**cloud_firewall_rules_set_retrieve**](CloudApi.md#cloud_firewall_rules_set_retrieve) | **GET** /api/cloud/firewall-rules-set/{id}/ | 
[**cloud_firewall_rules_set_rules_create**](CloudApi.md#cloud_firewall_rules_set_rules_create) | **POST** /api/cloud/firewall-rules-set/{rules_set_id}/rules/ | 
[**cloud_firewall_rules_set_rules_destroy**](CloudApi.md#cloud_firewall_rules_set_rules_destroy) | **DELETE** /api/cloud/firewall-rules-set/{rules_set_id}/rules/{rule_id}/ | 
[**cloud_firewall_rules_set_rules_list**](CloudApi.md#cloud_firewall_rules_set_rules_list) | **GET** /api/cloud/firewall-rules-set/{rules_set_id}/rules/ | 
[**cloud_firewall_rules_set_rules_partial_update**](CloudApi.md#cloud_firewall_rules_set_rules_partial_update) | **PATCH** /api/cloud/firewall-rules-set/{rules_set_id}/rules/{rule_id}/ | 
[**cloud_firewall_rules_set_rules_retrieve**](CloudApi.md#cloud_firewall_rules_set_rules_retrieve) | **GET** /api/cloud/firewall-rules-set/{rules_set_id}/rules/{rule_id}/ | 
[**cloud_firewall_rules_set_rules_update**](CloudApi.md#cloud_firewall_rules_set_rules_update) | **PUT** /api/cloud/firewall-rules-set/{rules_set_id}/rules/{rule_id}/ | 
[**cloud_firewall_rules_set_update**](CloudApi.md#cloud_firewall_rules_set_update) | **PUT** /api/cloud/firewall-rules-set/{id}/ | 
[**cloud_floating_ipv4_authorizations_list**](CloudApi.md#cloud_floating_ipv4_authorizations_list) | **GET** /api/cloud/floating-ipv4/{id}/authorizations/ | 
[**cloud_floating_ipv4_authorize_create**](CloudApi.md#cloud_floating_ipv4_authorize_create) | **POST** /api/cloud/floating-ipv4/{id}/authorize/ | 
[**cloud_floating_ipv4_create**](CloudApi.md#cloud_floating_ipv4_create) | **POST** /api/cloud/floating-ipv4/ | 
[**cloud_floating_ipv4_destroy**](CloudApi.md#cloud_floating_ipv4_destroy) | **DELETE** /api/cloud/floating-ipv4/{id}/ | 
[**cloud_floating_ipv4_list**](CloudApi.md#cloud_floating_ipv4_list) | **GET** /api/cloud/floating-ipv4/ | 
[**cloud_floating_ipv4_rdns_create**](CloudApi.md#cloud_floating_ipv4_rdns_create) | **POST** /api/cloud/floating-ipv4/{id}/rdns/ | 
[**cloud_floating_ipv4_rdns_retrieve**](CloudApi.md#cloud_floating_ipv4_rdns_retrieve) | **GET** /api/cloud/floating-ipv4/{id}/rdns/ | 
[**cloud_floating_ipv4_retrieve**](CloudApi.md#cloud_floating_ipv4_retrieve) | **GET** /api/cloud/floating-ipv4/{id}/ | 
[**cloud_floating_ipv4_unauthorize_create**](CloudApi.md#cloud_floating_ipv4_unauthorize_create) | **POST** /api/cloud/floating-ipv4/{id}/unauthorize/ | 
[**cloud_floating_ipv6_authorizations_list**](CloudApi.md#cloud_floating_ipv6_authorizations_list) | **GET** /api/cloud/floating-ipv6/{id}/authorizations/ | 
[**cloud_floating_ipv6_authorize_create**](CloudApi.md#cloud_floating_ipv6_authorize_create) | **POST** /api/cloud/floating-ipv6/{id}/authorize/ | 
[**cloud_floating_ipv6_create**](CloudApi.md#cloud_floating_ipv6_create) | **POST** /api/cloud/floating-ipv6/ | 
[**cloud_floating_ipv6_destroy**](CloudApi.md#cloud_floating_ipv6_destroy) | **DELETE** /api/cloud/floating-ipv6/{id}/ | 
[**cloud_floating_ipv6_list**](CloudApi.md#cloud_floating_ipv6_list) | **GET** /api/cloud/floating-ipv6/ | 
[**cloud_floating_ipv6_rdns_create**](CloudApi.md#cloud_floating_ipv6_rdns_create) | **POST** /api/cloud/floating-ipv6/{id}/rdns/ | 
[**cloud_floating_ipv6_rdns_retrieve**](CloudApi.md#cloud_floating_ipv6_rdns_retrieve) | **GET** /api/cloud/floating-ipv6/{id}/rdns/ | 
[**cloud_floating_ipv6_retrieve**](CloudApi.md#cloud_floating_ipv6_retrieve) | **GET** /api/cloud/floating-ipv6/{id}/ | 
[**cloud_floating_ipv6_unauthorize_create**](CloudApi.md#cloud_floating_ipv6_unauthorize_create) | **POST** /api/cloud/floating-ipv6/{id}/unauthorize/ | 
[**cloud_gateways_create**](CloudApi.md#cloud_gateways_create) | **POST** /api/cloud/gateways/ | 
[**cloud_gateways_destroy**](CloudApi.md#cloud_gateways_destroy) | **DELETE** /api/cloud/gateways/{id}/ | 
[**cloud_gateways_firewall_rules_create**](CloudApi.md#cloud_gateways_firewall_rules_create) | **POST** /api/cloud/gateways/{gateway_id}/firewall-rules/ | 
[**cloud_gateways_firewall_rules_destroy**](CloudApi.md#cloud_gateways_firewall_rules_destroy) | **DELETE** /api/cloud/gateways/{gateway_id}/firewall-rules/{id}/ | 
[**cloud_gateways_firewall_rules_list**](CloudApi.md#cloud_gateways_firewall_rules_list) | **GET** /api/cloud/gateways/{gateway_id}/firewall-rules/ | 
[**cloud_gateways_firewall_rules_move_create**](CloudApi.md#cloud_gateways_firewall_rules_move_create) | **POST** /api/cloud/gateways/{gateway_id}/firewall-rules/{id}/move/ | 
[**cloud_gateways_firewall_rules_partial_update**](CloudApi.md#cloud_gateways_firewall_rules_partial_update) | **PATCH** /api/cloud/gateways/{gateway_id}/firewall-rules/{id}/ | 
[**cloud_gateways_firewall_rules_retrieve**](CloudApi.md#cloud_gateways_firewall_rules_retrieve) | **GET** /api/cloud/gateways/{gateway_id}/firewall-rules/{id}/ | 
[**cloud_gateways_list**](CloudApi.md#cloud_gateways_list) | **GET** /api/cloud/gateways/ | 
[**cloud_gateways_listeners_create**](CloudApi.md#cloud_gateways_listeners_create) | **POST** /api/cloud/gateways/{gateway_id}/listeners/ | 
[**cloud_gateways_listeners_destroy**](CloudApi.md#cloud_gateways_listeners_destroy) | **DELETE** /api/cloud/gateways/{gateway_id}/listeners/{id}/ | 
[**cloud_gateways_listeners_list**](CloudApi.md#cloud_gateways_listeners_list) | **GET** /api/cloud/gateways/{gateway_id}/listeners/ | 
[**cloud_gateways_listeners_partial_update**](CloudApi.md#cloud_gateways_listeners_partial_update) | **PATCH** /api/cloud/gateways/{gateway_id}/listeners/{id}/ | 
[**cloud_gateways_listeners_retrieve**](CloudApi.md#cloud_gateways_listeners_retrieve) | **GET** /api/cloud/gateways/{gateway_id}/listeners/{id}/ | 
[**cloud_gateways_listeners_routes_create**](CloudApi.md#cloud_gateways_listeners_routes_create) | **POST** /api/cloud/gateways/{gateway_id}/listeners/{listener_id}/routes/ | 
[**cloud_gateways_listeners_routes_destroy**](CloudApi.md#cloud_gateways_listeners_routes_destroy) | **DELETE** /api/cloud/gateways/{gateway_id}/listeners/{listener_id}/routes/{id}/ | 
[**cloud_gateways_listeners_routes_list**](CloudApi.md#cloud_gateways_listeners_routes_list) | **GET** /api/cloud/gateways/{gateway_id}/listeners/{listener_id}/routes/ | 
[**cloud_gateways_listeners_routes_partial_update**](CloudApi.md#cloud_gateways_listeners_routes_partial_update) | **PATCH** /api/cloud/gateways/{gateway_id}/listeners/{listener_id}/routes/{id}/ | 
[**cloud_gateways_listeners_routes_retrieve**](CloudApi.md#cloud_gateways_listeners_routes_retrieve) | **GET** /api/cloud/gateways/{gateway_id}/listeners/{listener_id}/routes/{id}/ | 
[**cloud_gateways_networks_create**](CloudApi.md#cloud_gateways_networks_create) | **POST** /api/cloud/gateways/{gateway_id}/networks/ | 
[**cloud_gateways_networks_destroy**](CloudApi.md#cloud_gateways_networks_destroy) | **DELETE** /api/cloud/gateways/{gateway_id}/networks/{network_id}/ | 
[**cloud_gateways_networks_list**](CloudApi.md#cloud_gateways_networks_list) | **GET** /api/cloud/gateways/{gateway_id}/networks/ | 
[**cloud_gateways_networks_partial_update**](CloudApi.md#cloud_gateways_networks_partial_update) | **PATCH** /api/cloud/gateways/{gateway_id}/networks/{network_id}/ | 
[**cloud_gateways_networks_retrieve**](CloudApi.md#cloud_gateways_networks_retrieve) | **GET** /api/cloud/gateways/{gateway_id}/networks/{network_id}/ | 
[**cloud_gateways_operations_list**](CloudApi.md#cloud_gateways_operations_list) | **GET** /api/cloud/gateways/{gateway_id}/operations/ | 
[**cloud_gateways_operations_retrieve**](CloudApi.md#cloud_gateways_operations_retrieve) | **GET** /api/cloud/gateways/{gateway_id}/operations/{id}/ | 
[**cloud_gateways_partial_update**](CloudApi.md#cloud_gateways_partial_update) | **PATCH** /api/cloud/gateways/{id}/ | 
[**cloud_gateways_pools_backends_create**](CloudApi.md#cloud_gateways_pools_backends_create) | **POST** /api/cloud/gateways/{gateway_id}/pools/{pool_id}/backends/ | 
[**cloud_gateways_pools_backends_destroy**](CloudApi.md#cloud_gateways_pools_backends_destroy) | **DELETE** /api/cloud/gateways/{gateway_id}/pools/{pool_id}/backends/{id}/ | 
[**cloud_gateways_pools_backends_list**](CloudApi.md#cloud_gateways_pools_backends_list) | **GET** /api/cloud/gateways/{gateway_id}/pools/{pool_id}/backends/ | 
[**cloud_gateways_pools_backends_partial_update**](CloudApi.md#cloud_gateways_pools_backends_partial_update) | **PATCH** /api/cloud/gateways/{gateway_id}/pools/{pool_id}/backends/{id}/ | 
[**cloud_gateways_pools_backends_retrieve**](CloudApi.md#cloud_gateways_pools_backends_retrieve) | **GET** /api/cloud/gateways/{gateway_id}/pools/{pool_id}/backends/{id}/ | 
[**cloud_gateways_pools_create**](CloudApi.md#cloud_gateways_pools_create) | **POST** /api/cloud/gateways/{gateway_id}/pools/ | 
[**cloud_gateways_pools_destroy**](CloudApi.md#cloud_gateways_pools_destroy) | **DELETE** /api/cloud/gateways/{gateway_id}/pools/{id}/ | 
[**cloud_gateways_pools_list**](CloudApi.md#cloud_gateways_pools_list) | **GET** /api/cloud/gateways/{gateway_id}/pools/ | 
[**cloud_gateways_pools_partial_update**](CloudApi.md#cloud_gateways_pools_partial_update) | **PATCH** /api/cloud/gateways/{gateway_id}/pools/{id}/ | 
[**cloud_gateways_pools_retrieve**](CloudApi.md#cloud_gateways_pools_retrieve) | **GET** /api/cloud/gateways/{gateway_id}/pools/{id}/ | 
[**cloud_gateways_port_forwards_create**](CloudApi.md#cloud_gateways_port_forwards_create) | **POST** /api/cloud/gateways/{gateway_id}/port-forwards/ | 
[**cloud_gateways_port_forwards_destroy**](CloudApi.md#cloud_gateways_port_forwards_destroy) | **DELETE** /api/cloud/gateways/{gateway_id}/port-forwards/{id}/ | 
[**cloud_gateways_port_forwards_list**](CloudApi.md#cloud_gateways_port_forwards_list) | **GET** /api/cloud/gateways/{gateway_id}/port-forwards/ | 
[**cloud_gateways_port_forwards_partial_update**](CloudApi.md#cloud_gateways_port_forwards_partial_update) | **PATCH** /api/cloud/gateways/{gateway_id}/port-forwards/{id}/ | 
[**cloud_gateways_port_forwards_retrieve**](CloudApi.md#cloud_gateways_port_forwards_retrieve) | **GET** /api/cloud/gateways/{gateway_id}/port-forwards/{id}/ | 
[**cloud_gateways_reenroll_create**](CloudApi.md#cloud_gateways_reenroll_create) | **POST** /api/cloud/gateways/{id}/reenroll/ | 
[**cloud_gateways_retrieve**](CloudApi.md#cloud_gateways_retrieve) | **GET** /api/cloud/gateways/{id}/ | 
[**cloud_gateways_status_retrieve**](CloudApi.md#cloud_gateways_status_retrieve) | **GET** /api/cloud/gateways/{id}/status/ | 
[**cloud_generations_list**](CloudApi.md#cloud_generations_list) | **GET** /api/cloud/generations/ | List hardware generations
[**cloud_generations_retrieve**](CloudApi.md#cloud_generations_retrieve) | **GET** /api/cloud/generations/{slug}/ | 
[**cloud_images_list**](CloudApi.md#cloud_images_list) | **GET** /api/cloud/images/ | 
[**cloud_images_retrieve**](CloudApi.md#cloud_images_retrieve) | **GET** /api/cloud/images/{id}/ | 
[**cloud_ipv4_create**](CloudApi.md#cloud_ipv4_create) | **POST** /api/cloud/ipv4/ | 
[**cloud_ipv4_destroy**](CloudApi.md#cloud_ipv4_destroy) | **DELETE** /api/cloud/ipv4/{id}/ | 
[**cloud_ipv4_detach_create**](CloudApi.md#cloud_ipv4_detach_create) | **POST** /api/cloud/ipv4/{id}/detach/ | 
[**cloud_ipv4_list**](CloudApi.md#cloud_ipv4_list) | **GET** /api/cloud/ipv4/ | 
[**cloud_ipv4_rdns_create**](CloudApi.md#cloud_ipv4_rdns_create) | **POST** /api/cloud/ipv4/{id}/rdns/ | 
[**cloud_ipv4_rdns_retrieve**](CloudApi.md#cloud_ipv4_rdns_retrieve) | **GET** /api/cloud/ipv4/{id}/rdns/ | 
[**cloud_ipv4_retrieve**](CloudApi.md#cloud_ipv4_retrieve) | **GET** /api/cloud/ipv4/{id}/ | 
[**cloud_ipv6_create**](CloudApi.md#cloud_ipv6_create) | **POST** /api/cloud/ipv6/ | 
[**cloud_ipv6_destroy**](CloudApi.md#cloud_ipv6_destroy) | **DELETE** /api/cloud/ipv6/{id}/ | 
[**cloud_ipv6_detach_create**](CloudApi.md#cloud_ipv6_detach_create) | **POST** /api/cloud/ipv6/{id}/detach/ | 
[**cloud_ipv6_list**](CloudApi.md#cloud_ipv6_list) | **GET** /api/cloud/ipv6/ | 
[**cloud_ipv6_rdns_create**](CloudApi.md#cloud_ipv6_rdns_create) | **POST** /api/cloud/ipv6/{id}/rdns/ | 
[**cloud_ipv6_rdns_retrieve**](CloudApi.md#cloud_ipv6_rdns_retrieve) | **GET** /api/cloud/ipv6/{id}/rdns/ | 
[**cloud_ipv6_retrieve**](CloudApi.md#cloud_ipv6_retrieve) | **GET** /api/cloud/ipv6/{id}/ | 
[**cloud_private_networks_add_server_create**](CloudApi.md#cloud_private_networks_add_server_create) | **POST** /api/cloud/private-networks/{id}/add-server/ | 
[**cloud_private_networks_apply_route_create**](CloudApi.md#cloud_private_networks_apply_route_create) | **POST** /api/cloud/private-networks/{id}/apply-route/ | 
[**cloud_private_networks_create**](CloudApi.md#cloud_private_networks_create) | **POST** /api/cloud/private-networks/ | 
[**cloud_private_networks_destroy**](CloudApi.md#cloud_private_networks_destroy) | **DELETE** /api/cloud/private-networks/{id}/ | 
[**cloud_private_networks_list**](CloudApi.md#cloud_private_networks_list) | **GET** /api/cloud/private-networks/ | 
[**cloud_private_networks_partial_update**](CloudApi.md#cloud_private_networks_partial_update) | **PATCH** /api/cloud/private-networks/{id}/ | 
[**cloud_private_networks_remove_server_create**](CloudApi.md#cloud_private_networks_remove_server_create) | **POST** /api/cloud/private-networks/{id}/remove-server/ | 
[**cloud_private_networks_retrieve**](CloudApi.md#cloud_private_networks_retrieve) | **GET** /api/cloud/private-networks/{id}/ | 
[**cloud_private_networks_route_status_retrieve**](CloudApi.md#cloud_private_networks_route_status_retrieve) | **GET** /api/cloud/private-networks/{id}/route-status/ | 
[**cloud_private_networks_update**](CloudApi.md#cloud_private_networks_update) | **PUT** /api/cloud/private-networks/{id}/ | 
[**cloud_server_packages_by_generation_retrieve**](CloudApi.md#cloud_server_packages_by_generation_retrieve) | **GET** /api/cloud/server-packages/by-generation/ | 
[**cloud_server_packages_list**](CloudApi.md#cloud_server_packages_list) | **GET** /api/cloud/server-packages/ | 
[**cloud_server_packages_retrieve**](CloudApi.md#cloud_server_packages_retrieve) | **GET** /api/cloud/server-packages/{id}/ | 
[**cloud_servers_activity_retrieve**](CloudApi.md#cloud_servers_activity_retrieve) | **GET** /api/cloud/servers/{id}/activity/ | 
[**cloud_servers_attach_ipv4_create**](CloudApi.md#cloud_servers_attach_ipv4_create) | **POST** /api/cloud/servers/{id}/attach-ipv4/ | 
[**cloud_servers_attach_ipv6_create**](CloudApi.md#cloud_servers_attach_ipv6_create) | **POST** /api/cloud/servers/{id}/attach-ipv6/ | 
[**cloud_servers_boot_isos_list**](CloudApi.md#cloud_servers_boot_isos_list) | **GET** /api/cloud/servers/{id}/boot-isos/ | 
[**cloud_servers_console_create**](CloudApi.md#cloud_servers_console_create) | **POST** /api/cloud/servers/{id}/console/ | 
[**cloud_servers_create**](CloudApi.md#cloud_servers_create) | **POST** /api/cloud/servers/ | 
[**cloud_servers_destroy**](CloudApi.md#cloud_servers_destroy) | **DELETE** /api/cloud/servers/{id}/ | 
[**cloud_servers_destroy_protection_create**](CloudApi.md#cloud_servers_destroy_protection_create) | **POST** /api/cloud/servers/{id}/destroy-protection/ | 
[**cloud_servers_detach_ipv4_create**](CloudApi.md#cloud_servers_detach_ipv4_create) | **POST** /api/cloud/servers/{id}/detach-ipv4/ | 
[**cloud_servers_detach_ipv6_create**](CloudApi.md#cloud_servers_detach_ipv6_create) | **POST** /api/cloud/servers/{id}/detach-ipv6/ | 
[**cloud_servers_list**](CloudApi.md#cloud_servers_list) | **GET** /api/cloud/servers/ | 
[**cloud_servers_modify_generation_create**](CloudApi.md#cloud_servers_modify_generation_create) | **POST** /api/cloud/servers/{id}/modify-generation/ | 
[**cloud_servers_modify_package_create**](CloudApi.md#cloud_servers_modify_package_create) | **POST** /api/cloud/servers/{id}/modify-package/ | 
[**cloud_servers_monitoring_events_list**](CloudApi.md#cloud_servers_monitoring_events_list) | **GET** /api/cloud/servers/{id}/monitoring/events/ | 
[**cloud_servers_monitoring_retrieve**](CloudApi.md#cloud_servers_monitoring_retrieve) | **GET** /api/cloud/servers/{id}/monitoring/ | 
[**cloud_servers_monitoring_update**](CloudApi.md#cloud_servers_monitoring_update) | **PUT** /api/cloud/servers/{id}/monitoring/ | 
[**cloud_servers_partial_update**](CloudApi.md#cloud_servers_partial_update) | **PATCH** /api/cloud/servers/{id}/ | 
[**cloud_servers_power_management_create**](CloudApi.md#cloud_servers_power_management_create) | **POST** /api/cloud/servers/{id}/power-management/ | 
[**cloud_servers_power_management_retrieve**](CloudApi.md#cloud_servers_power_management_retrieve) | **GET** /api/cloud/servers/{id}/power-management/ | 
[**cloud_servers_public_interface_create**](CloudApi.md#cloud_servers_public_interface_create) | **POST** /api/cloud/servers/{id}/public-interface/ | 
[**cloud_servers_public_interface_destroy**](CloudApi.md#cloud_servers_public_interface_destroy) | **DELETE** /api/cloud/servers/{id}/public-interface/ | 
[**cloud_servers_public_interface_retrieve**](CloudApi.md#cloud_servers_public_interface_retrieve) | **GET** /api/cloud/servers/{id}/public-interface/ | 
[**cloud_servers_rescue_enter_create**](CloudApi.md#cloud_servers_rescue_enter_create) | **POST** /api/cloud/servers/{id}/rescue/enter/ | 
[**cloud_servers_rescue_exit_create**](CloudApi.md#cloud_servers_rescue_exit_create) | **POST** /api/cloud/servers/{id}/rescue/exit/ | 
[**cloud_servers_retrieve**](CloudApi.md#cloud_servers_retrieve) | **GET** /api/cloud/servers/{id}/ | 
[**cloud_servers_retry_provision_create**](CloudApi.md#cloud_servers_retry_provision_create) | **POST** /api/cloud/servers/{id}/retry-provision/ | 
[**cloud_servers_snapshots_create**](CloudApi.md#cloud_servers_snapshots_create) | **POST** /api/cloud/servers/{id}/snapshots/ | 
[**cloud_servers_snapshots_destroy**](CloudApi.md#cloud_servers_snapshots_destroy) | **DELETE** /api/cloud/servers/{id}/snapshots/{snapshot_name}/ | 
[**cloud_servers_snapshots_list**](CloudApi.md#cloud_servers_snapshots_list) | **GET** /api/cloud/servers/{id}/snapshots/ | 
[**cloud_servers_snapshots_rollback_create**](CloudApi.md#cloud_servers_snapshots_rollback_create) | **POST** /api/cloud/servers/{id}/snapshots/{snapshot_name}/rollback/ | 
[**cloud_servers_traffic_retrieve**](CloudApi.md#cloud_servers_traffic_retrieve) | **GET** /api/cloud/servers/{id}/traffic/ | 
[**cloud_servers_update**](CloudApi.md#cloud_servers_update) | **PUT** /api/cloud/servers/{id}/ | 
[**cloud_servers_usage_retrieve**](CloudApi.md#cloud_servers_usage_retrieve) | **GET** /api/cloud/servers/{id}/usage/ | 
[**cloud_servers_volumes_create**](CloudApi.md#cloud_servers_volumes_create) | **POST** /api/cloud/servers/{server_id}/volumes/ | 
[**cloud_servers_volumes_destroy**](CloudApi.md#cloud_servers_volumes_destroy) | **DELETE** /api/cloud/servers/{server_id}/volumes/{volume_id}/ | 
[**cloud_servers_volumes_list**](CloudApi.md#cloud_servers_volumes_list) | **GET** /api/cloud/servers/{server_id}/volumes/ | 
[**cloud_servers_volumes_partial_update**](CloudApi.md#cloud_servers_volumes_partial_update) | **PATCH** /api/cloud/servers/{server_id}/volumes/{volume_id}/ | 
[**cloud_servers_volumes_retrieve**](CloudApi.md#cloud_servers_volumes_retrieve) | **GET** /api/cloud/servers/{server_id}/volumes/{volume_id}/ | 
[**cloud_servers_volumes_update**](CloudApi.md#cloud_servers_volumes_update) | **PUT** /api/cloud/servers/{server_id}/volumes/{volume_id}/ | 
[**cloud_storage_products_list**](CloudApi.md#cloud_storage_products_list) | **GET** /api/cloud/storage-products/ | 
[**cloud_storage_products_retrieve**](CloudApi.md#cloud_storage_products_retrieve) | **GET** /api/cloud/storage-products/{id}/ | 
[**cloud_volumes_attach_create**](CloudApi.md#cloud_volumes_attach_create) | **POST** /api/cloud/volumes/{id}/attach/ | 
[**cloud_volumes_destroy**](CloudApi.md#cloud_volumes_destroy) | **DELETE** /api/cloud/volumes/{id}/ | 
[**cloud_volumes_detach_create**](CloudApi.md#cloud_volumes_detach_create) | **POST** /api/cloud/volumes/{id}/detach/ | 
[**cloud_volumes_list**](CloudApi.md#cloud_volumes_list) | **GET** /api/cloud/volumes/ | 
[**cloud_volumes_partial_update**](CloudApi.md#cloud_volumes_partial_update) | **PATCH** /api/cloud/volumes/{id}/ | 
[**cloud_volumes_retrieve**](CloudApi.md#cloud_volumes_retrieve) | **GET** /api/cloud/volumes/{id}/ | 
[**cloud_volumes_update**](CloudApi.md#cloud_volumes_update) | **PUT** /api/cloud/volumes/{id}/ | 


# **cloud_buckets_create**
> Bucket cloud_buckets_create(bucket_create_request)

Create a bucket

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.bucket import Bucket
from pidginhost_sdk.models.bucket_create_request import BucketCreateRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    bucket_create_request = pidginhost_sdk.BucketCreateRequest() # BucketCreateRequest | 

    try:
        api_response = api_instance.cloud_buckets_create(bucket_create_request)
        print("The response of CloudApi->cloud_buckets_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_buckets_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bucket_create_request** | [**BucketCreateRequest**](BucketCreateRequest.md)|  | 

### Return type

[**Bucket**](Bucket.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_buckets_credentials_reveal_create**
> BucketCredentials cloud_buckets_credentials_reveal_create(id)

Reveal bucket credentials

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.bucket_credentials import BucketCredentials
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this S3 bucket.

    try:
        api_response = api_instance.cloud_buckets_credentials_reveal_create(id)
        print("The response of CloudApi->cloud_buckets_credentials_reveal_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_buckets_credentials_reveal_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this S3 bucket. | 

### Return type

[**BucketCredentials**](BucketCredentials.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  * Cache-Control - Prevents clients and intermediaries from caching credentials. <br>  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_buckets_credentials_rotate_create**
> BucketCredentials cloud_buckets_credentials_rotate_create(id)

Rotate bucket credentials

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.bucket_credentials import BucketCredentials
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this S3 bucket.

    try:
        api_response = api_instance.cloud_buckets_credentials_rotate_create(id)
        print("The response of CloudApi->cloud_buckets_credentials_rotate_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_buckets_credentials_rotate_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this S3 bucket. | 

### Return type

[**BucketCredentials**](BucketCredentials.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  * Cache-Control - Prevents clients and intermediaries from caching credentials. <br>  |
**409** |  |  -  |
**502** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_buckets_destroy**
> BucketCancelResponse cloud_buckets_destroy(id)

Cancel a bucket

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.bucket_cancel_response import BucketCancelResponse
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this S3 bucket.

    try:
        api_response = api_instance.cloud_buckets_destroy(id)
        print("The response of CloudApi->cloud_buckets_destroy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_buckets_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this S3 bucket. | 

### Return type

[**BucketCancelResponse**](BucketCancelResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_buckets_destroy_protection_create**
> DestroyProtection cloud_buckets_destroy_protection_create(id, destroy_protection_request)

Enable or disable destroy protection.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.destroy_protection import DestroyProtection
from pidginhost_sdk.models.destroy_protection_request import DestroyProtectionRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this S3 bucket.
    destroy_protection_request = pidginhost_sdk.DestroyProtectionRequest() # DestroyProtectionRequest | 

    try:
        api_response = api_instance.cloud_buckets_destroy_protection_create(id, destroy_protection_request)
        print("The response of CloudApi->cloud_buckets_destroy_protection_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_buckets_destroy_protection_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this S3 bucket. | 
 **destroy_protection_request** | [**DestroyProtectionRequest**](DestroyProtectionRequest.md)|  | 

### Return type

[**DestroyProtection**](DestroyProtection.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_buckets_list**
> List[Bucket] cloud_buckets_list()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.bucket import Bucket
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)

    try:
        api_response = api_instance.cloud_buckets_list()
        print("The response of CloudApi->cloud_buckets_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_buckets_list: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[Bucket]**](Bucket.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_buckets_resize_create**
> Bucket cloud_buckets_resize_create(id, bucket_resize_request)

Resize a bucket

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.bucket import Bucket
from pidginhost_sdk.models.bucket_resize_request import BucketResizeRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this S3 bucket.
    bucket_resize_request = pidginhost_sdk.BucketResizeRequest() # BucketResizeRequest | 

    try:
        api_response = api_instance.cloud_buckets_resize_create(id, bucket_resize_request)
        print("The response of CloudApi->cloud_buckets_resize_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_buckets_resize_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this S3 bucket. | 
 **bucket_resize_request** | [**BucketResizeRequest**](BucketResizeRequest.md)|  | 

### Return type

[**Bucket**](Bucket.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_buckets_retrieve**
> Bucket cloud_buckets_retrieve(id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.bucket import Bucket
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this S3 bucket.

    try:
        api_response = api_instance.cloud_buckets_retrieve(id)
        print("The response of CloudApi->cloud_buckets_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_buckets_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this S3 bucket. | 

### Return type

[**Bucket**](Bucket.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_buckets_retry_provision_create**
> Bucket cloud_buckets_retry_provision_create(id)

Retry a bucket that could not be created

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.bucket import Bucket
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this S3 bucket.

    try:
        api_response = api_instance.cloud_buckets_retry_provision_create(id)
        print("The response of CloudApi->cloud_buckets_retry_provision_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_buckets_retry_provision_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this S3 bucket. | 

### Return type

[**Bucket**](Bucket.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_buckets_visibility_create**
> Bucket cloud_buckets_visibility_create(id, bucket_visibility_request)

Set bucket visibility

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.bucket import Bucket
from pidginhost_sdk.models.bucket_visibility_request import BucketVisibilityRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this S3 bucket.
    bucket_visibility_request = pidginhost_sdk.BucketVisibilityRequest() # BucketVisibilityRequest | 

    try:
        api_response = api_instance.cloud_buckets_visibility_create(id, bucket_visibility_request)
        print("The response of CloudApi->cloud_buckets_visibility_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_buckets_visibility_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this S3 bucket. | 
 **bucket_visibility_request** | [**BucketVisibilityRequest**](BucketVisibilityRequest.md)|  | 

### Return type

[**Bucket**](Bucket.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |
**502** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_firewall_rules_set_create**
> FirewallRulesSet cloud_firewall_rules_set_create(firewall_rules_set_request)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.firewall_rules_set import FirewallRulesSet
from pidginhost_sdk.models.firewall_rules_set_request import FirewallRulesSetRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    firewall_rules_set_request = pidginhost_sdk.FirewallRulesSetRequest() # FirewallRulesSetRequest | 

    try:
        api_response = api_instance.cloud_firewall_rules_set_create(firewall_rules_set_request)
        print("The response of CloudApi->cloud_firewall_rules_set_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_firewall_rules_set_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **firewall_rules_set_request** | [**FirewallRulesSetRequest**](FirewallRulesSetRequest.md)|  | 

### Return type

[**FirewallRulesSet**](FirewallRulesSet.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_firewall_rules_set_destroy**
> cloud_firewall_rules_set_destroy(id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this firewall rules set.

    try:
        api_instance.cloud_firewall_rules_set_destroy(id)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_firewall_rules_set_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this firewall rules set. | 

### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No response body |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_firewall_rules_set_list**
> List[FirewallRulesSet] cloud_firewall_rules_set_list()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.firewall_rules_set import FirewallRulesSet
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)

    try:
        api_response = api_instance.cloud_firewall_rules_set_list()
        print("The response of CloudApi->cloud_firewall_rules_set_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_firewall_rules_set_list: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[FirewallRulesSet]**](FirewallRulesSet.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_firewall_rules_set_partial_update**
> FirewallRulesSet cloud_firewall_rules_set_partial_update(id, patched_firewall_rules_set_request=patched_firewall_rules_set_request)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.firewall_rules_set import FirewallRulesSet
from pidginhost_sdk.models.patched_firewall_rules_set_request import PatchedFirewallRulesSetRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this firewall rules set.
    patched_firewall_rules_set_request = pidginhost_sdk.PatchedFirewallRulesSetRequest() # PatchedFirewallRulesSetRequest |  (optional)

    try:
        api_response = api_instance.cloud_firewall_rules_set_partial_update(id, patched_firewall_rules_set_request=patched_firewall_rules_set_request)
        print("The response of CloudApi->cloud_firewall_rules_set_partial_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_firewall_rules_set_partial_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this firewall rules set. | 
 **patched_firewall_rules_set_request** | [**PatchedFirewallRulesSetRequest**](PatchedFirewallRulesSetRequest.md)|  | [optional] 

### Return type

[**FirewallRulesSet**](FirewallRulesSet.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_firewall_rules_set_retrieve**
> FirewallRulesSet cloud_firewall_rules_set_retrieve(id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.firewall_rules_set import FirewallRulesSet
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this firewall rules set.

    try:
        api_response = api_instance.cloud_firewall_rules_set_retrieve(id)
        print("The response of CloudApi->cloud_firewall_rules_set_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_firewall_rules_set_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this firewall rules set. | 

### Return type

[**FirewallRulesSet**](FirewallRulesSet.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_firewall_rules_set_rules_create**
> FirewallRule cloud_firewall_rules_set_rules_create(rules_set_id, firewall_rule_request)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.firewall_rule import FirewallRule
from pidginhost_sdk.models.firewall_rule_request import FirewallRuleRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    rules_set_id = 'rules_set_id_example' # str | 
    firewall_rule_request = pidginhost_sdk.FirewallRuleRequest() # FirewallRuleRequest | 

    try:
        api_response = api_instance.cloud_firewall_rules_set_rules_create(rules_set_id, firewall_rule_request)
        print("The response of CloudApi->cloud_firewall_rules_set_rules_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_firewall_rules_set_rules_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **rules_set_id** | **str**|  | 
 **firewall_rule_request** | [**FirewallRuleRequest**](FirewallRuleRequest.md)|  | 

### Return type

[**FirewallRule**](FirewallRule.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_firewall_rules_set_rules_destroy**
> cloud_firewall_rules_set_rules_destroy(rule_id, rules_set_id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    rule_id = 'rule_id_example' # str | 
    rules_set_id = 'rules_set_id_example' # str | 

    try:
        api_instance.cloud_firewall_rules_set_rules_destroy(rule_id, rules_set_id)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_firewall_rules_set_rules_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **rule_id** | **str**|  | 
 **rules_set_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No response body |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_firewall_rules_set_rules_list**
> List[FirewallRule] cloud_firewall_rules_set_rules_list(rules_set_id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.firewall_rule import FirewallRule
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    rules_set_id = 'rules_set_id_example' # str | 

    try:
        api_response = api_instance.cloud_firewall_rules_set_rules_list(rules_set_id)
        print("The response of CloudApi->cloud_firewall_rules_set_rules_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_firewall_rules_set_rules_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **rules_set_id** | **str**|  | 

### Return type

[**List[FirewallRule]**](FirewallRule.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_firewall_rules_set_rules_partial_update**
> FirewallRule cloud_firewall_rules_set_rules_partial_update(rule_id, rules_set_id, patched_firewall_rule_request=patched_firewall_rule_request)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.firewall_rule import FirewallRule
from pidginhost_sdk.models.patched_firewall_rule_request import PatchedFirewallRuleRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    rule_id = 'rule_id_example' # str | 
    rules_set_id = 'rules_set_id_example' # str | 
    patched_firewall_rule_request = pidginhost_sdk.PatchedFirewallRuleRequest() # PatchedFirewallRuleRequest |  (optional)

    try:
        api_response = api_instance.cloud_firewall_rules_set_rules_partial_update(rule_id, rules_set_id, patched_firewall_rule_request=patched_firewall_rule_request)
        print("The response of CloudApi->cloud_firewall_rules_set_rules_partial_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_firewall_rules_set_rules_partial_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **rule_id** | **str**|  | 
 **rules_set_id** | **str**|  | 
 **patched_firewall_rule_request** | [**PatchedFirewallRuleRequest**](PatchedFirewallRuleRequest.md)|  | [optional] 

### Return type

[**FirewallRule**](FirewallRule.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_firewall_rules_set_rules_retrieve**
> FirewallRule cloud_firewall_rules_set_rules_retrieve(rule_id, rules_set_id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.firewall_rule import FirewallRule
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    rule_id = 'rule_id_example' # str | 
    rules_set_id = 'rules_set_id_example' # str | 

    try:
        api_response = api_instance.cloud_firewall_rules_set_rules_retrieve(rule_id, rules_set_id)
        print("The response of CloudApi->cloud_firewall_rules_set_rules_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_firewall_rules_set_rules_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **rule_id** | **str**|  | 
 **rules_set_id** | **str**|  | 

### Return type

[**FirewallRule**](FirewallRule.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_firewall_rules_set_rules_update**
> FirewallRule cloud_firewall_rules_set_rules_update(rule_id, rules_set_id, firewall_rule_request)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.firewall_rule import FirewallRule
from pidginhost_sdk.models.firewall_rule_request import FirewallRuleRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    rule_id = 'rule_id_example' # str | 
    rules_set_id = 'rules_set_id_example' # str | 
    firewall_rule_request = pidginhost_sdk.FirewallRuleRequest() # FirewallRuleRequest | 

    try:
        api_response = api_instance.cloud_firewall_rules_set_rules_update(rule_id, rules_set_id, firewall_rule_request)
        print("The response of CloudApi->cloud_firewall_rules_set_rules_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_firewall_rules_set_rules_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **rule_id** | **str**|  | 
 **rules_set_id** | **str**|  | 
 **firewall_rule_request** | [**FirewallRuleRequest**](FirewallRuleRequest.md)|  | 

### Return type

[**FirewallRule**](FirewallRule.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_firewall_rules_set_update**
> FirewallRulesSet cloud_firewall_rules_set_update(id, firewall_rules_set_request)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.firewall_rules_set import FirewallRulesSet
from pidginhost_sdk.models.firewall_rules_set_request import FirewallRulesSetRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this firewall rules set.
    firewall_rules_set_request = pidginhost_sdk.FirewallRulesSetRequest() # FirewallRulesSetRequest | 

    try:
        api_response = api_instance.cloud_firewall_rules_set_update(id, firewall_rules_set_request)
        print("The response of CloudApi->cloud_firewall_rules_set_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_firewall_rules_set_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this firewall rules set. | 
 **firewall_rules_set_request** | [**FirewallRulesSetRequest**](FirewallRulesSetRequest.md)|  | 

### Return type

[**FirewallRulesSet**](FirewallRulesSet.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_floating_ipv4_authorizations_list**
> PaginatedFloatingIPAuthorizationList cloud_floating_ipv4_authorizations_list(id, page=page)

Manage floating IPv4 addresses. A floating IP can be authorized on multiple
VMs simultaneously; the customer asserts ownership inside the guest via
keepalived/VRRP.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_floating_ip_authorization_list import PaginatedFloatingIPAuthorizationList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this floating IPv4.
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_floating_ipv4_authorizations_list(id, page=page)
        print("The response of CloudApi->cloud_floating_ipv4_authorizations_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_floating_ipv4_authorizations_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this floating IPv4. | 
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedFloatingIPAuthorizationList**](PaginatedFloatingIPAuthorizationList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_floating_ipv4_authorize_create**
> FloatingIPv4AuthorizeResponse cloud_floating_ipv4_authorize_create(id, floating_ip_authorize_request)

Manage floating IPv4 addresses. A floating IP can be authorized on multiple
VMs simultaneously; the customer asserts ownership inside the guest via
keepalived/VRRP.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.floating_ip_authorize_request import FloatingIPAuthorizeRequest
from pidginhost_sdk.models.floating_ipv4_authorize_response import FloatingIPv4AuthorizeResponse
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this floating IPv4.
    floating_ip_authorize_request = pidginhost_sdk.FloatingIPAuthorizeRequest() # FloatingIPAuthorizeRequest | 

    try:
        api_response = api_instance.cloud_floating_ipv4_authorize_create(id, floating_ip_authorize_request)
        print("The response of CloudApi->cloud_floating_ipv4_authorize_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_floating_ipv4_authorize_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this floating IPv4. | 
 **floating_ip_authorize_request** | [**FloatingIPAuthorizeRequest**](FloatingIPAuthorizeRequest.md)|  | 

### Return type

[**FloatingIPv4AuthorizeResponse**](FloatingIPv4AuthorizeResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_floating_ipv4_create**
> FloatingIPv4 cloud_floating_ipv4_create(floating_ipv4_create_request=floating_ipv4_create_request)

Manage floating IPv4 addresses. A floating IP can be authorized on multiple
VMs simultaneously; the customer asserts ownership inside the guest via
keepalived/VRRP.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.floating_ipv4 import FloatingIPv4
from pidginhost_sdk.models.floating_ipv4_create_request import FloatingIPv4CreateRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    floating_ipv4_create_request = pidginhost_sdk.FloatingIPv4CreateRequest() # FloatingIPv4CreateRequest |  (optional)

    try:
        api_response = api_instance.cloud_floating_ipv4_create(floating_ipv4_create_request=floating_ipv4_create_request)
        print("The response of CloudApi->cloud_floating_ipv4_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_floating_ipv4_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **floating_ipv4_create_request** | [**FloatingIPv4CreateRequest**](FloatingIPv4CreateRequest.md)|  | [optional] 

### Return type

[**FloatingIPv4**](FloatingIPv4.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_floating_ipv4_destroy**
> cloud_floating_ipv4_destroy(id)

Manage floating IPv4 addresses. A floating IP can be authorized on multiple
VMs simultaneously; the customer asserts ownership inside the guest via
keepalived/VRRP.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this floating IPv4.

    try:
        api_instance.cloud_floating_ipv4_destroy(id)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_floating_ipv4_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this floating IPv4. | 

### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No response body |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_floating_ipv4_list**
> PaginatedFloatingIPv4List cloud_floating_ipv4_list(page=page)

Manage floating IPv4 addresses. A floating IP can be authorized on multiple
VMs simultaneously; the customer asserts ownership inside the guest via
keepalived/VRRP.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_floating_ipv4_list import PaginatedFloatingIPv4List
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_floating_ipv4_list(page=page)
        print("The response of CloudApi->cloud_floating_ipv4_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_floating_ipv4_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedFloatingIPv4List**](PaginatedFloatingIPv4List.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_floating_ipv4_rdns_create**
> ReverseDNS cloud_floating_ipv4_rdns_create(id, reverse_dns_request)

Get or update reverse DNS (PTR) for the IPv4 address wrapped by this floating IP.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.reverse_dns import ReverseDNS
from pidginhost_sdk.models.reverse_dns_request import ReverseDNSRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this floating IPv4.
    reverse_dns_request = pidginhost_sdk.ReverseDNSRequest() # ReverseDNSRequest | 

    try:
        api_response = api_instance.cloud_floating_ipv4_rdns_create(id, reverse_dns_request)
        print("The response of CloudApi->cloud_floating_ipv4_rdns_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_floating_ipv4_rdns_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this floating IPv4. | 
 **reverse_dns_request** | [**ReverseDNSRequest**](ReverseDNSRequest.md)|  | 

### Return type

[**ReverseDNS**](ReverseDNS.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_floating_ipv4_rdns_retrieve**
> ReverseDNS cloud_floating_ipv4_rdns_retrieve(id)

Get or update reverse DNS (PTR) for the IPv4 address wrapped by this floating IP.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.reverse_dns import ReverseDNS
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this floating IPv4.

    try:
        api_response = api_instance.cloud_floating_ipv4_rdns_retrieve(id)
        print("The response of CloudApi->cloud_floating_ipv4_rdns_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_floating_ipv4_rdns_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this floating IPv4. | 

### Return type

[**ReverseDNS**](ReverseDNS.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_floating_ipv4_retrieve**
> FloatingIPv4 cloud_floating_ipv4_retrieve(id)

Manage floating IPv4 addresses. A floating IP can be authorized on multiple
VMs simultaneously; the customer asserts ownership inside the guest via
keepalived/VRRP.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.floating_ipv4 import FloatingIPv4
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this floating IPv4.

    try:
        api_response = api_instance.cloud_floating_ipv4_retrieve(id)
        print("The response of CloudApi->cloud_floating_ipv4_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_floating_ipv4_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this floating IPv4. | 

### Return type

[**FloatingIPv4**](FloatingIPv4.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_floating_ipv4_unauthorize_create**
> FloatingIPv4UnauthorizeResponse cloud_floating_ipv4_unauthorize_create(id, floating_ip_authorize_request)

Manage floating IPv4 addresses. A floating IP can be authorized on multiple
VMs simultaneously; the customer asserts ownership inside the guest via
keepalived/VRRP.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.floating_ip_authorize_request import FloatingIPAuthorizeRequest
from pidginhost_sdk.models.floating_ipv4_unauthorize_response import FloatingIPv4UnauthorizeResponse
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this floating IPv4.
    floating_ip_authorize_request = pidginhost_sdk.FloatingIPAuthorizeRequest() # FloatingIPAuthorizeRequest | 

    try:
        api_response = api_instance.cloud_floating_ipv4_unauthorize_create(id, floating_ip_authorize_request)
        print("The response of CloudApi->cloud_floating_ipv4_unauthorize_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_floating_ipv4_unauthorize_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this floating IPv4. | 
 **floating_ip_authorize_request** | [**FloatingIPAuthorizeRequest**](FloatingIPAuthorizeRequest.md)|  | 

### Return type

[**FloatingIPv4UnauthorizeResponse**](FloatingIPv4UnauthorizeResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_floating_ipv6_authorizations_list**
> PaginatedFloatingIPAuthorizationList cloud_floating_ipv6_authorizations_list(id, page=page)

Manage floating IPv6 addresses.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_floating_ip_authorization_list import PaginatedFloatingIPAuthorizationList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this floating IPv6.
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_floating_ipv6_authorizations_list(id, page=page)
        print("The response of CloudApi->cloud_floating_ipv6_authorizations_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_floating_ipv6_authorizations_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this floating IPv6. | 
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedFloatingIPAuthorizationList**](PaginatedFloatingIPAuthorizationList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_floating_ipv6_authorize_create**
> FloatingIPv6AuthorizeResponse cloud_floating_ipv6_authorize_create(id, floating_ip_authorize_request)

Manage floating IPv6 addresses.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.floating_ip_authorize_request import FloatingIPAuthorizeRequest
from pidginhost_sdk.models.floating_ipv6_authorize_response import FloatingIPv6AuthorizeResponse
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this floating IPv6.
    floating_ip_authorize_request = pidginhost_sdk.FloatingIPAuthorizeRequest() # FloatingIPAuthorizeRequest | 

    try:
        api_response = api_instance.cloud_floating_ipv6_authorize_create(id, floating_ip_authorize_request)
        print("The response of CloudApi->cloud_floating_ipv6_authorize_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_floating_ipv6_authorize_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this floating IPv6. | 
 **floating_ip_authorize_request** | [**FloatingIPAuthorizeRequest**](FloatingIPAuthorizeRequest.md)|  | 

### Return type

[**FloatingIPv6AuthorizeResponse**](FloatingIPv6AuthorizeResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_floating_ipv6_create**
> FloatingIPv6 cloud_floating_ipv6_create(floating_ipv6_create_request=floating_ipv6_create_request)

Manage floating IPv6 addresses.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.floating_ipv6 import FloatingIPv6
from pidginhost_sdk.models.floating_ipv6_create_request import FloatingIPv6CreateRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    floating_ipv6_create_request = pidginhost_sdk.FloatingIPv6CreateRequest() # FloatingIPv6CreateRequest |  (optional)

    try:
        api_response = api_instance.cloud_floating_ipv6_create(floating_ipv6_create_request=floating_ipv6_create_request)
        print("The response of CloudApi->cloud_floating_ipv6_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_floating_ipv6_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **floating_ipv6_create_request** | [**FloatingIPv6CreateRequest**](FloatingIPv6CreateRequest.md)|  | [optional] 

### Return type

[**FloatingIPv6**](FloatingIPv6.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_floating_ipv6_destroy**
> cloud_floating_ipv6_destroy(id)

Manage floating IPv6 addresses.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this floating IPv6.

    try:
        api_instance.cloud_floating_ipv6_destroy(id)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_floating_ipv6_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this floating IPv6. | 

### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No response body |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_floating_ipv6_list**
> PaginatedFloatingIPv6List cloud_floating_ipv6_list(page=page)

Manage floating IPv6 addresses.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_floating_ipv6_list import PaginatedFloatingIPv6List
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_floating_ipv6_list(page=page)
        print("The response of CloudApi->cloud_floating_ipv6_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_floating_ipv6_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedFloatingIPv6List**](PaginatedFloatingIPv6List.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_floating_ipv6_rdns_create**
> ReverseDNS cloud_floating_ipv6_rdns_create(id, reverse_dns_request)

Get or update reverse DNS (PTR) for the IPv6 address wrapped by this floating IP.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.reverse_dns import ReverseDNS
from pidginhost_sdk.models.reverse_dns_request import ReverseDNSRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this floating IPv6.
    reverse_dns_request = pidginhost_sdk.ReverseDNSRequest() # ReverseDNSRequest | 

    try:
        api_response = api_instance.cloud_floating_ipv6_rdns_create(id, reverse_dns_request)
        print("The response of CloudApi->cloud_floating_ipv6_rdns_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_floating_ipv6_rdns_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this floating IPv6. | 
 **reverse_dns_request** | [**ReverseDNSRequest**](ReverseDNSRequest.md)|  | 

### Return type

[**ReverseDNS**](ReverseDNS.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_floating_ipv6_rdns_retrieve**
> ReverseDNS cloud_floating_ipv6_rdns_retrieve(id)

Get or update reverse DNS (PTR) for the IPv6 address wrapped by this floating IP.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.reverse_dns import ReverseDNS
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this floating IPv6.

    try:
        api_response = api_instance.cloud_floating_ipv6_rdns_retrieve(id)
        print("The response of CloudApi->cloud_floating_ipv6_rdns_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_floating_ipv6_rdns_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this floating IPv6. | 

### Return type

[**ReverseDNS**](ReverseDNS.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_floating_ipv6_retrieve**
> FloatingIPv6 cloud_floating_ipv6_retrieve(id)

Manage floating IPv6 addresses.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.floating_ipv6 import FloatingIPv6
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this floating IPv6.

    try:
        api_response = api_instance.cloud_floating_ipv6_retrieve(id)
        print("The response of CloudApi->cloud_floating_ipv6_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_floating_ipv6_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this floating IPv6. | 

### Return type

[**FloatingIPv6**](FloatingIPv6.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_floating_ipv6_unauthorize_create**
> FloatingIPv6UnauthorizeResponse cloud_floating_ipv6_unauthorize_create(id, floating_ip_authorize_request)

Manage floating IPv6 addresses.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.floating_ip_authorize_request import FloatingIPAuthorizeRequest
from pidginhost_sdk.models.floating_ipv6_unauthorize_response import FloatingIPv6UnauthorizeResponse
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this floating IPv6.
    floating_ip_authorize_request = pidginhost_sdk.FloatingIPAuthorizeRequest() # FloatingIPAuthorizeRequest | 

    try:
        api_response = api_instance.cloud_floating_ipv6_unauthorize_create(id, floating_ip_authorize_request)
        print("The response of CloudApi->cloud_floating_ipv6_unauthorize_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_floating_ipv6_unauthorize_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this floating IPv6. | 
 **floating_ip_authorize_request** | [**FloatingIPAuthorizeRequest**](FloatingIPAuthorizeRequest.md)|  | 

### Return type

[**FloatingIPv6UnauthorizeResponse**](FloatingIPv6UnauthorizeResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_create**
> Gateway cloud_gateways_create(gateway_create_request)

Reserve a gateway and queue its provisioning (spec 11.1); its state shows the progress.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway import Gateway
from pidginhost_sdk.models.gateway_create_request import GatewayCreateRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_create_request = pidginhost_sdk.GatewayCreateRequest() # GatewayCreateRequest | 

    try:
        api_response = api_instance.cloud_gateways_create(gateway_create_request)
        print("The response of CloudApi->cloud_gateways_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_create_request** | [**GatewayCreateRequest**](GatewayCreateRequest.md)|  | 

### Return type

[**Gateway**](Gateway.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  * Location - The cluster&#39;s encryption status resource, to poll for the outcome. <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_destroy**
> GatewayOperation cloud_gateways_destroy(id, networks=networks, revision=revision, servers=servers)

Delete the gateway (spec 11.5): its VM is destroyed, then its networks and IPv4 are released.
Without the preview's revision, networks and servers, 409 with a fresh preview.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_operation import GatewayOperation
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 'id_example' # str | 
    networks = [56] # List[int] | The preview's network ids. (optional)
    revision = 56 # int | The gateway's desired revision from the preview; without it, a preview. (optional)
    servers = [56] # List[int] | The preview's server ids. (optional)

    try:
        api_response = api_instance.cloud_gateways_destroy(id, networks=networks, revision=revision, servers=servers)
        print("The response of CloudApi->cloud_gateways_destroy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **networks** | [**List[int]**](int.md)| The preview&#39;s network ids. | [optional] 
 **revision** | **int**| The gateway&#39;s desired revision from the preview; without it, a preview. | [optional] 
 **servers** | [**List[int]**](int.md)| The preview&#39;s server ids. | [optional] 

### Return type

[**GatewayOperation**](GatewayOperation.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  * Location - The cluster&#39;s encryption status resource, to poll for the outcome. <br>  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_firewall_rules_create**
> GatewayFirewallRule cloud_gateways_firewall_rules_create(gateway_id, gateway_firewall_rule_write_request)

Add a rule after the last one (spec 5.7); it is pending until the agent applies its revision.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_firewall_rule import GatewayFirewallRule
from pidginhost_sdk.models.gateway_firewall_rule_write_request import GatewayFirewallRuleWriteRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    gateway_firewall_rule_write_request = pidginhost_sdk.GatewayFirewallRuleWriteRequest() # GatewayFirewallRuleWriteRequest | 

    try:
        api_response = api_instance.cloud_gateways_firewall_rules_create(gateway_id, gateway_firewall_rule_write_request)
        print("The response of CloudApi->cloud_gateways_firewall_rules_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_firewall_rules_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **gateway_firewall_rule_write_request** | [**GatewayFirewallRuleWriteRequest**](GatewayFirewallRuleWriteRequest.md)|  | 

### Return type

[**GatewayFirewallRule**](GatewayFirewallRule.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_firewall_rules_destroy**
> GatewayOperation cloud_gateways_firewall_rules_destroy(gateway_id, id, revision=revision)

Delete a rule (spec 5.11): 202 with the record the agent's acknowledgement completes. Without
the preview's revision, 409 with a fresh one.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_operation import GatewayOperation
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 
    revision = 56 # int | The gateway's desired revision from the preview; without it, a preview. (optional)

    try:
        api_response = api_instance.cloud_gateways_firewall_rules_destroy(gateway_id, id, revision=revision)
        print("The response of CloudApi->cloud_gateways_firewall_rules_destroy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_firewall_rules_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 
 **revision** | **int**| The gateway&#39;s desired revision from the preview; without it, a preview. | [optional] 

### Return type

[**GatewayOperation**](GatewayOperation.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  * Location - The cluster&#39;s encryption status resource, to poll for the outcome. <br>  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_firewall_rules_list**
> PaginatedGatewayFirewallRuleList cloud_gateways_firewall_rules_list(gateway_id, page=page)

A gateway's firewall rules, in evaluation order

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_gateway_firewall_rule_list import PaginatedGatewayFirewallRuleList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_gateways_firewall_rules_list(gateway_id, page=page)
        print("The response of CloudApi->cloud_gateways_firewall_rules_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_firewall_rules_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedGatewayFirewallRuleList**](PaginatedGatewayFirewallRuleList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_firewall_rules_move_create**
> GatewayFirewallRule cloud_gateways_firewall_rules_move_create(gateway_id, id, gateway_firewall_move_request, revision=revision)

Move a rule to a position, the others keeping their order. Without the preview's revision,
409 with a fresh one.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_firewall_move_request import GatewayFirewallMoveRequest
from pidginhost_sdk.models.gateway_firewall_rule import GatewayFirewallRule
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 
    gateway_firewall_move_request = pidginhost_sdk.GatewayFirewallMoveRequest() # GatewayFirewallMoveRequest | 
    revision = 56 # int | The gateway's desired revision from the preview; without it, a preview. (optional)

    try:
        api_response = api_instance.cloud_gateways_firewall_rules_move_create(gateway_id, id, gateway_firewall_move_request, revision=revision)
        print("The response of CloudApi->cloud_gateways_firewall_rules_move_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_firewall_rules_move_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 
 **gateway_firewall_move_request** | [**GatewayFirewallMoveRequest**](GatewayFirewallMoveRequest.md)|  | 
 **revision** | **int**| The gateway&#39;s desired revision from the preview; without it, a preview. | [optional] 

### Return type

[**GatewayFirewallRule**](GatewayFirewallRule.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_firewall_rules_partial_update**
> GatewayFirewallRule cloud_gateways_firewall_rules_partial_update(gateway_id, id, patched_gateway_firewall_rule_write_request=patched_gateway_firewall_rule_write_request)

Change a rule's fields; a source or destination is replaced whole. Its position stays.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_firewall_rule import GatewayFirewallRule
from pidginhost_sdk.models.patched_gateway_firewall_rule_write_request import PatchedGatewayFirewallRuleWriteRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 
    patched_gateway_firewall_rule_write_request = pidginhost_sdk.PatchedGatewayFirewallRuleWriteRequest() # PatchedGatewayFirewallRuleWriteRequest |  (optional)

    try:
        api_response = api_instance.cloud_gateways_firewall_rules_partial_update(gateway_id, id, patched_gateway_firewall_rule_write_request=patched_gateway_firewall_rule_write_request)
        print("The response of CloudApi->cloud_gateways_firewall_rules_partial_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_firewall_rules_partial_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 
 **patched_gateway_firewall_rule_write_request** | [**PatchedGatewayFirewallRuleWriteRequest**](PatchedGatewayFirewallRuleWriteRequest.md)|  | [optional] 

### Return type

[**GatewayFirewallRule**](GatewayFirewallRule.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_firewall_rules_retrieve**
> GatewayFirewallRule cloud_gateways_firewall_rules_retrieve(gateway_id, id)

A gateway's firewall rules, in evaluation order

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_firewall_rule import GatewayFirewallRule
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 

    try:
        api_response = api_instance.cloud_gateways_firewall_rules_retrieve(gateway_id, id)
        print("The response of CloudApi->cloud_gateways_firewall_rules_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_firewall_rules_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 

### Return type

[**GatewayFirewallRule**](GatewayFirewallRule.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_list**
> PaginatedGatewayList cloud_gateways_list(page=page)

Manage gateways

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_gateway_list import PaginatedGatewayList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_gateways_list(page=page)
        print("The response of CloudApi->cloud_gateways_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedGatewayList**](PaginatedGatewayList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_listeners_create**
> GatewayLBListener cloud_gateways_listeners_create(gateway_id, gateway_lb_listener_write_request=gateway_lb_listener_write_request)

Add a listener (spec 6.8): tcp and udp name a pool, http takes routes. Pending until applied.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_lb_listener import GatewayLBListener
from pidginhost_sdk.models.gateway_lb_listener_write_request import GatewayLBListenerWriteRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    gateway_lb_listener_write_request = pidginhost_sdk.GatewayLBListenerWriteRequest() # GatewayLBListenerWriteRequest |  (optional)

    try:
        api_response = api_instance.cloud_gateways_listeners_create(gateway_id, gateway_lb_listener_write_request=gateway_lb_listener_write_request)
        print("The response of CloudApi->cloud_gateways_listeners_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_listeners_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **gateway_lb_listener_write_request** | [**GatewayLBListenerWriteRequest**](GatewayLBListenerWriteRequest.md)|  | [optional] 

### Return type

[**GatewayLBListener**](GatewayLBListener.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_listeners_destroy**
> GatewayOperation cloud_gateways_listeners_destroy(gateway_id, id, revision=revision)

Delete a listener and its routes (spec 5.11): 202 with the record the agent's acknowledgement
completes. Without the preview's revision, 409 with a fresh one.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_operation import GatewayOperation
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 
    revision = 56 # int | The gateway's desired revision from the preview; without it, a preview. (optional)

    try:
        api_response = api_instance.cloud_gateways_listeners_destroy(gateway_id, id, revision=revision)
        print("The response of CloudApi->cloud_gateways_listeners_destroy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_listeners_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 
 **revision** | **int**| The gateway&#39;s desired revision from the preview; without it, a preview. | [optional] 

### Return type

[**GatewayOperation**](GatewayOperation.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  * Location - The cluster&#39;s encryption status resource, to poll for the outcome. <br>  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_listeners_list**
> PaginatedGatewayLBListenerList cloud_gateways_listeners_list(gateway_id, page=page)

A gateway's load balancer listeners

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_gateway_lb_listener_list import PaginatedGatewayLBListenerList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_gateways_listeners_list(gateway_id, page=page)
        print("The response of CloudApi->cloud_gateways_listeners_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_listeners_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedGatewayLBListenerList**](PaginatedGatewayLBListenerList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_listeners_partial_update**
> GatewayLBListener cloud_gateways_listeners_partial_update(gateway_id, id, patched_gateway_lb_listener_write_request=patched_gateway_lb_listener_write_request)

Change a listener's pool, sources, comment or enabled flag; protocol, port and mode are fixed.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_lb_listener import GatewayLBListener
from pidginhost_sdk.models.patched_gateway_lb_listener_write_request import PatchedGatewayLBListenerWriteRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 
    patched_gateway_lb_listener_write_request = pidginhost_sdk.PatchedGatewayLBListenerWriteRequest() # PatchedGatewayLBListenerWriteRequest |  (optional)

    try:
        api_response = api_instance.cloud_gateways_listeners_partial_update(gateway_id, id, patched_gateway_lb_listener_write_request=patched_gateway_lb_listener_write_request)
        print("The response of CloudApi->cloud_gateways_listeners_partial_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_listeners_partial_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 
 **patched_gateway_lb_listener_write_request** | [**PatchedGatewayLBListenerWriteRequest**](PatchedGatewayLBListenerWriteRequest.md)|  | [optional] 

### Return type

[**GatewayLBListener**](GatewayLBListener.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_listeners_retrieve**
> GatewayLBListener cloud_gateways_listeners_retrieve(gateway_id, id)

A gateway's load balancer listeners

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_lb_listener import GatewayLBListener
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 

    try:
        api_response = api_instance.cloud_gateways_listeners_retrieve(gateway_id, id)
        print("The response of CloudApi->cloud_gateways_listeners_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_listeners_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 

### Return type

[**GatewayLBListener**](GatewayLBListener.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_listeners_routes_create**
> GatewayRoute cloud_gateways_listeners_routes_create(gateway_id, listener_id, gateway_route_write_request=gateway_route_write_request)

Add a route (spec 5.6): hostnames and a path prefix to a pool. Pending until applied.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_route import GatewayRoute
from pidginhost_sdk.models.gateway_route_write_request import GatewayRouteWriteRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    listener_id = 56 # int | 
    gateway_route_write_request = pidginhost_sdk.GatewayRouteWriteRequest() # GatewayRouteWriteRequest |  (optional)

    try:
        api_response = api_instance.cloud_gateways_listeners_routes_create(gateway_id, listener_id, gateway_route_write_request=gateway_route_write_request)
        print("The response of CloudApi->cloud_gateways_listeners_routes_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_listeners_routes_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **listener_id** | **int**|  | 
 **gateway_route_write_request** | [**GatewayRouteWriteRequest**](GatewayRouteWriteRequest.md)|  | [optional] 

### Return type

[**GatewayRoute**](GatewayRoute.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_listeners_routes_destroy**
> GatewayOperation cloud_gateways_listeners_routes_destroy(gateway_id, id, listener_id, revision=revision)

Delete a route (spec 5.11): 202 with the record the agent's acknowledgement completes. Without
the preview's revision, 409 with a fresh one.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_operation import GatewayOperation
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 
    listener_id = 56 # int | 
    revision = 56 # int | The gateway's desired revision from the preview; without it, a preview. (optional)

    try:
        api_response = api_instance.cloud_gateways_listeners_routes_destroy(gateway_id, id, listener_id, revision=revision)
        print("The response of CloudApi->cloud_gateways_listeners_routes_destroy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_listeners_routes_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 
 **listener_id** | **int**|  | 
 **revision** | **int**| The gateway&#39;s desired revision from the preview; without it, a preview. | [optional] 

### Return type

[**GatewayOperation**](GatewayOperation.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  * Location - The cluster&#39;s encryption status resource, to poll for the outcome. <br>  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_listeners_routes_list**
> PaginatedGatewayRouteList cloud_gateways_listeners_routes_list(gateway_id, listener_id, page=page)

An http listener's routes

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_gateway_route_list import PaginatedGatewayRouteList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    listener_id = 56 # int | 
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_gateways_listeners_routes_list(gateway_id, listener_id, page=page)
        print("The response of CloudApi->cloud_gateways_listeners_routes_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_listeners_routes_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **listener_id** | **int**|  | 
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedGatewayRouteList**](PaginatedGatewayRouteList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_listeners_routes_partial_update**
> GatewayRoute cloud_gateways_listeners_routes_partial_update(gateway_id, id, listener_id, patched_gateway_route_write_request=patched_gateway_route_write_request)

Change a route; hostnames are replaced whole.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_route import GatewayRoute
from pidginhost_sdk.models.patched_gateway_route_write_request import PatchedGatewayRouteWriteRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 
    listener_id = 56 # int | 
    patched_gateway_route_write_request = pidginhost_sdk.PatchedGatewayRouteWriteRequest() # PatchedGatewayRouteWriteRequest |  (optional)

    try:
        api_response = api_instance.cloud_gateways_listeners_routes_partial_update(gateway_id, id, listener_id, patched_gateway_route_write_request=patched_gateway_route_write_request)
        print("The response of CloudApi->cloud_gateways_listeners_routes_partial_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_listeners_routes_partial_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 
 **listener_id** | **int**|  | 
 **patched_gateway_route_write_request** | [**PatchedGatewayRouteWriteRequest**](PatchedGatewayRouteWriteRequest.md)|  | [optional] 

### Return type

[**GatewayRoute**](GatewayRoute.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_listeners_routes_retrieve**
> GatewayRoute cloud_gateways_listeners_routes_retrieve(gateway_id, id, listener_id)

An http listener's routes

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_route import GatewayRoute
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 
    listener_id = 56 # int | 

    try:
        api_response = api_instance.cloud_gateways_listeners_routes_retrieve(gateway_id, id, listener_id)
        print("The response of CloudApi->cloud_gateways_listeners_routes_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_listeners_routes_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 
 **listener_id** | **int**|  | 

### Return type

[**GatewayRoute**](GatewayRoute.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_networks_create**
> GatewayOperation cloud_gateways_networks_create(gateway_id, gateway_network_create_request)

Attach a network (spec 11.3): the operation reserves it and hotplugs the gateway's NIC.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_network_create_request import GatewayNetworkCreateRequest
from pidginhost_sdk.models.gateway_operation import GatewayOperation
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    gateway_network_create_request = pidginhost_sdk.GatewayNetworkCreateRequest() # GatewayNetworkCreateRequest | 

    try:
        api_response = api_instance.cloud_gateways_networks_create(gateway_id, gateway_network_create_request)
        print("The response of CloudApi->cloud_gateways_networks_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_networks_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **gateway_network_create_request** | [**GatewayNetworkCreateRequest**](GatewayNetworkCreateRequest.md)|  | 

### Return type

[**GatewayOperation**](GatewayOperation.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  * Location - The cluster&#39;s encryption status resource, to poll for the outcome. <br>  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_networks_destroy**
> GatewayOperation cloud_gateways_networks_destroy(gateway_id, network_id, revision=revision, servers=servers)

Detach a network (spec 11.3). Without the preview's revision and servers, 409 with a fresh preview.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_operation import GatewayOperation
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    network_id = 56 # int | 
    revision = 56 # int | The gateway's desired revision from the preview; without it, a preview. (optional)
    servers = [56] # List[int] | The preview's server ids. (optional)

    try:
        api_response = api_instance.cloud_gateways_networks_destroy(gateway_id, network_id, revision=revision, servers=servers)
        print("The response of CloudApi->cloud_gateways_networks_destroy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_networks_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **network_id** | **int**|  | 
 **revision** | **int**| The gateway&#39;s desired revision from the preview; without it, a preview. | [optional] 
 **servers** | [**List[int]**](int.md)| The preview&#39;s server ids. | [optional] 

### Return type

[**GatewayOperation**](GatewayOperation.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  * Location - The cluster&#39;s encryption status resource, to poll for the outcome. <br>  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_networks_list**
> PaginatedGatewayNetworkList cloud_gateways_networks_list(gateway_id, page=page)

A gateway's private networks, by network id

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_gateway_network_list import PaginatedGatewayNetworkList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_gateways_networks_list(gateway_id, page=page)
        print("The response of CloudApi->cloud_gateways_networks_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_networks_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedGatewayNetworkList**](PaginatedGatewayNetworkList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_networks_partial_update**
> GatewayNetwork cloud_gateways_networks_partial_update(gateway_id, network_id, revision=revision, servers=servers, patched_gateway_network_update_request=patched_gateway_network_update_request)

Switch a router network's SNAT (spec 6.4). Turning it off without the preview's revision and
servers answers 409 with a fresh preview; the change is pending until the agent applies it.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_network import GatewayNetwork
from pidginhost_sdk.models.patched_gateway_network_update_request import PatchedGatewayNetworkUpdateRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    network_id = 56 # int | 
    revision = 56 # int | The gateway's desired revision from the preview; without it, a preview. (optional)
    servers = [56] # List[int] | The preview's server ids. (optional)
    patched_gateway_network_update_request = pidginhost_sdk.PatchedGatewayNetworkUpdateRequest() # PatchedGatewayNetworkUpdateRequest |  (optional)

    try:
        api_response = api_instance.cloud_gateways_networks_partial_update(gateway_id, network_id, revision=revision, servers=servers, patched_gateway_network_update_request=patched_gateway_network_update_request)
        print("The response of CloudApi->cloud_gateways_networks_partial_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_networks_partial_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **network_id** | **int**|  | 
 **revision** | **int**| The gateway&#39;s desired revision from the preview; without it, a preview. | [optional] 
 **servers** | [**List[int]**](int.md)| The preview&#39;s server ids. | [optional] 
 **patched_gateway_network_update_request** | [**PatchedGatewayNetworkUpdateRequest**](PatchedGatewayNetworkUpdateRequest.md)|  | [optional] 

### Return type

[**GatewayNetwork**](GatewayNetwork.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_networks_retrieve**
> GatewayNetwork cloud_gateways_networks_retrieve(gateway_id, network_id)

A gateway's private networks, by network id

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_network import GatewayNetwork
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    network_id = 56 # int | 

    try:
        api_response = api_instance.cloud_gateways_networks_retrieve(gateway_id, network_id)
        print("The response of CloudApi->cloud_gateways_networks_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_networks_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **network_id** | **int**|  | 

### Return type

[**GatewayNetwork**](GatewayNetwork.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_operations_list**
> PaginatedGatewayOperationList cloud_gateways_operations_list(gateway_id, page=page)

A gateway's operations, newest first

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_gateway_operation_list import PaginatedGatewayOperationList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_gateways_operations_list(gateway_id, page=page)
        print("The response of CloudApi->cloud_gateways_operations_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_operations_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedGatewayOperationList**](PaginatedGatewayOperationList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_operations_retrieve**
> GatewayOperation cloud_gateways_operations_retrieve(gateway_id, id)

A gateway's operations, newest first

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_operation import GatewayOperation
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 'id_example' # str | 

    try:
        api_response = api_instance.cloud_gateways_operations_retrieve(gateway_id, id)
        print("The response of CloudApi->cloud_gateways_operations_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_operations_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **str**|  | 

### Return type

[**GatewayOperation**](GatewayOperation.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_partial_update**
> Gateway cloud_gateways_partial_update(id, patched_gateway_update_request=patched_gateway_update_request)

Rename the gateway or change its maintenance window. The name is not compiled, so no revision
follows; a new window reaches the agent in a new revision (spec 11.4).

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway import Gateway
from pidginhost_sdk.models.patched_gateway_update_request import PatchedGatewayUpdateRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 'id_example' # str | 
    patched_gateway_update_request = pidginhost_sdk.PatchedGatewayUpdateRequest() # PatchedGatewayUpdateRequest |  (optional)

    try:
        api_response = api_instance.cloud_gateways_partial_update(id, patched_gateway_update_request=patched_gateway_update_request)
        print("The response of CloudApi->cloud_gateways_partial_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_partial_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **patched_gateway_update_request** | [**PatchedGatewayUpdateRequest**](PatchedGatewayUpdateRequest.md)|  | [optional] 

### Return type

[**Gateway**](Gateway.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_pools_backends_create**
> GatewayBackend cloud_gateways_pools_backends_create(gateway_id, pool_id, gateway_backend_write_request=gateway_backend_write_request)

Add a server to the pool (spec 5.5); it is pending until the agent applies its revision.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_backend import GatewayBackend
from pidginhost_sdk.models.gateway_backend_write_request import GatewayBackendWriteRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    pool_id = 56 # int | 
    gateway_backend_write_request = pidginhost_sdk.GatewayBackendWriteRequest() # GatewayBackendWriteRequest |  (optional)

    try:
        api_response = api_instance.cloud_gateways_pools_backends_create(gateway_id, pool_id, gateway_backend_write_request=gateway_backend_write_request)
        print("The response of CloudApi->cloud_gateways_pools_backends_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_pools_backends_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **pool_id** | **int**|  | 
 **gateway_backend_write_request** | [**GatewayBackendWriteRequest**](GatewayBackendWriteRequest.md)|  | [optional] 

### Return type

[**GatewayBackend**](GatewayBackend.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_pools_backends_destroy**
> GatewayOperation cloud_gateways_pools_backends_destroy(gateway_id, id, pool_id, revision=revision)

Remove a server (spec 5.11): 202 with the record the agent's acknowledgement completes. Without
the preview's revision, 409 with a fresh one.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_operation import GatewayOperation
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 
    pool_id = 56 # int | 
    revision = 56 # int | The gateway's desired revision from the preview; without it, a preview. (optional)

    try:
        api_response = api_instance.cloud_gateways_pools_backends_destroy(gateway_id, id, pool_id, revision=revision)
        print("The response of CloudApi->cloud_gateways_pools_backends_destroy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_pools_backends_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 
 **pool_id** | **int**|  | 
 **revision** | **int**| The gateway&#39;s desired revision from the preview; without it, a preview. | [optional] 

### Return type

[**GatewayOperation**](GatewayOperation.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  * Location - The cluster&#39;s encryption status resource, to poll for the outcome. <br>  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_pools_backends_list**
> PaginatedGatewayBackendList cloud_gateways_pools_backends_list(gateway_id, pool_id, page=page)

A backend pool's servers

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_gateway_backend_list import PaginatedGatewayBackendList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    pool_id = 56 # int | 
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_gateways_pools_backends_list(gateway_id, pool_id, page=page)
        print("The response of CloudApi->cloud_gateways_pools_backends_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_pools_backends_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **pool_id** | **int**|  | 
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedGatewayBackendList**](PaginatedGatewayBackendList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_pools_backends_partial_update**
> GatewayBackend cloud_gateways_pools_backends_partial_update(gateway_id, id, pool_id, patched_gateway_backend_write_request=patched_gateway_backend_write_request)

Change a server. The last enabled server of a pool in use cannot be disabled.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_backend import GatewayBackend
from pidginhost_sdk.models.patched_gateway_backend_write_request import PatchedGatewayBackendWriteRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 
    pool_id = 56 # int | 
    patched_gateway_backend_write_request = pidginhost_sdk.PatchedGatewayBackendWriteRequest() # PatchedGatewayBackendWriteRequest |  (optional)

    try:
        api_response = api_instance.cloud_gateways_pools_backends_partial_update(gateway_id, id, pool_id, patched_gateway_backend_write_request=patched_gateway_backend_write_request)
        print("The response of CloudApi->cloud_gateways_pools_backends_partial_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_pools_backends_partial_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 
 **pool_id** | **int**|  | 
 **patched_gateway_backend_write_request** | [**PatchedGatewayBackendWriteRequest**](PatchedGatewayBackendWriteRequest.md)|  | [optional] 

### Return type

[**GatewayBackend**](GatewayBackend.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_pools_backends_retrieve**
> GatewayBackend cloud_gateways_pools_backends_retrieve(gateway_id, id, pool_id)

A backend pool's servers

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_backend import GatewayBackend
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 
    pool_id = 56 # int | 

    try:
        api_response = api_instance.cloud_gateways_pools_backends_retrieve(gateway_id, id, pool_id)
        print("The response of CloudApi->cloud_gateways_pools_backends_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_pools_backends_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 
 **pool_id** | **int**|  | 

### Return type

[**GatewayBackend**](GatewayBackend.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_pools_create**
> GatewayBackendPool cloud_gateways_pools_create(gateway_id, gateway_backend_pool_write_request=gateway_backend_pool_write_request)

Add a backend pool (spec 5.5); it is pending until the agent applies its revision.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_backend_pool import GatewayBackendPool
from pidginhost_sdk.models.gateway_backend_pool_write_request import GatewayBackendPoolWriteRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    gateway_backend_pool_write_request = pidginhost_sdk.GatewayBackendPoolWriteRequest() # GatewayBackendPoolWriteRequest |  (optional)

    try:
        api_response = api_instance.cloud_gateways_pools_create(gateway_id, gateway_backend_pool_write_request=gateway_backend_pool_write_request)
        print("The response of CloudApi->cloud_gateways_pools_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_pools_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **gateway_backend_pool_write_request** | [**GatewayBackendPoolWriteRequest**](GatewayBackendPoolWriteRequest.md)|  | [optional] 

### Return type

[**GatewayBackendPool**](GatewayBackendPool.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_pools_destroy**
> GatewayOperation cloud_gateways_pools_destroy(gateway_id, id, revision=revision)

Delete an unused pool and its servers (spec 5.11): 202 with the record the agent's acknowledgement
completes. Without the preview's revision, 409 with a fresh one.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_operation import GatewayOperation
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 
    revision = 56 # int | The gateway's desired revision from the preview; without it, a preview. (optional)

    try:
        api_response = api_instance.cloud_gateways_pools_destroy(gateway_id, id, revision=revision)
        print("The response of CloudApi->cloud_gateways_pools_destroy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_pools_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 
 **revision** | **int**| The gateway&#39;s desired revision from the preview; without it, a preview. | [optional] 

### Return type

[**GatewayOperation**](GatewayOperation.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  * Location - The cluster&#39;s encryption status resource, to poll for the outcome. <br>  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_pools_list**
> PaginatedGatewayBackendPoolList cloud_gateways_pools_list(gateway_id, page=page)

A gateway's backend pools

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_gateway_backend_pool_list import PaginatedGatewayBackendPoolList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_gateways_pools_list(gateway_id, page=page)
        print("The response of CloudApi->cloud_gateways_pools_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_pools_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedGatewayBackendPoolList**](PaginatedGatewayBackendPoolList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_pools_partial_update**
> GatewayBackendPool cloud_gateways_pools_partial_update(gateway_id, id, patched_gateway_backend_pool_write_request=patched_gateway_backend_pool_write_request)

Change a pool; health_check takes the fields to change. Every listener and route on it must still fit.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_backend_pool import GatewayBackendPool
from pidginhost_sdk.models.patched_gateway_backend_pool_write_request import PatchedGatewayBackendPoolWriteRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 
    patched_gateway_backend_pool_write_request = pidginhost_sdk.PatchedGatewayBackendPoolWriteRequest() # PatchedGatewayBackendPoolWriteRequest |  (optional)

    try:
        api_response = api_instance.cloud_gateways_pools_partial_update(gateway_id, id, patched_gateway_backend_pool_write_request=patched_gateway_backend_pool_write_request)
        print("The response of CloudApi->cloud_gateways_pools_partial_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_pools_partial_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 
 **patched_gateway_backend_pool_write_request** | [**PatchedGatewayBackendPoolWriteRequest**](PatchedGatewayBackendPoolWriteRequest.md)|  | [optional] 

### Return type

[**GatewayBackendPool**](GatewayBackendPool.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_pools_retrieve**
> GatewayBackendPool cloud_gateways_pools_retrieve(gateway_id, id)

A gateway's backend pools

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_backend_pool import GatewayBackendPool
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 

    try:
        api_response = api_instance.cloud_gateways_pools_retrieve(gateway_id, id)
        print("The response of CloudApi->cloud_gateways_pools_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_pools_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 

### Return type

[**GatewayBackendPool**](GatewayBackendPool.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_port_forwards_create**
> GatewayForward cloud_gateways_port_forwards_create(gateway_id, gateway_forward_write_request)

Add a port forward (spec 6.7); it is pending until the agent applies its revision.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_forward import GatewayForward
from pidginhost_sdk.models.gateway_forward_write_request import GatewayForwardWriteRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    gateway_forward_write_request = pidginhost_sdk.GatewayForwardWriteRequest() # GatewayForwardWriteRequest | 

    try:
        api_response = api_instance.cloud_gateways_port_forwards_create(gateway_id, gateway_forward_write_request)
        print("The response of CloudApi->cloud_gateways_port_forwards_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_port_forwards_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **gateway_forward_write_request** | [**GatewayForwardWriteRequest**](GatewayForwardWriteRequest.md)|  | 

### Return type

[**GatewayForward**](GatewayForward.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_port_forwards_destroy**
> GatewayOperation cloud_gateways_port_forwards_destroy(gateway_id, id, revision=revision)

Delete a forward (spec 5.11): 202 with the record the agent's acknowledgement completes. Without
the preview's revision, 409 with a fresh one.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_operation import GatewayOperation
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 
    revision = 56 # int | The gateway's desired revision from the preview; without it, a preview. (optional)

    try:
        api_response = api_instance.cloud_gateways_port_forwards_destroy(gateway_id, id, revision=revision)
        print("The response of CloudApi->cloud_gateways_port_forwards_destroy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_port_forwards_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 
 **revision** | **int**| The gateway&#39;s desired revision from the preview; without it, a preview. | [optional] 

### Return type

[**GatewayOperation**](GatewayOperation.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  * Location - The cluster&#39;s encryption status resource, to poll for the outcome. <br>  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_port_forwards_list**
> PaginatedGatewayForwardList cloud_gateways_port_forwards_list(gateway_id, page=page)

A gateway's port forwards

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_gateway_forward_list import PaginatedGatewayForwardList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_gateways_port_forwards_list(gateway_id, page=page)
        print("The response of CloudApi->cloud_gateways_port_forwards_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_port_forwards_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedGatewayForwardList**](PaginatedGatewayForwardList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_port_forwards_partial_update**
> GatewayForward cloud_gateways_port_forwards_partial_update(gateway_id, id, patched_gateway_forward_write_request=patched_gateway_forward_write_request)

Change a forward's fields; public_ports and target are each replaced whole.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_forward import GatewayForward
from pidginhost_sdk.models.patched_gateway_forward_write_request import PatchedGatewayForwardWriteRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 
    patched_gateway_forward_write_request = pidginhost_sdk.PatchedGatewayForwardWriteRequest() # PatchedGatewayForwardWriteRequest |  (optional)

    try:
        api_response = api_instance.cloud_gateways_port_forwards_partial_update(gateway_id, id, patched_gateway_forward_write_request=patched_gateway_forward_write_request)
        print("The response of CloudApi->cloud_gateways_port_forwards_partial_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_port_forwards_partial_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 
 **patched_gateway_forward_write_request** | [**PatchedGatewayForwardWriteRequest**](PatchedGatewayForwardWriteRequest.md)|  | [optional] 

### Return type

[**GatewayForward**](GatewayForward.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_port_forwards_retrieve**
> GatewayForward cloud_gateways_port_forwards_retrieve(gateway_id, id)

A gateway's port forwards

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_forward import GatewayForward
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    gateway_id = 56 # int | 
    id = 56 # int | 

    try:
        api_response = api_instance.cloud_gateways_port_forwards_retrieve(gateway_id, id)
        print("The response of CloudApi->cloud_gateways_port_forwards_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_port_forwards_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gateway_id** | **int**|  | 
 **id** | **int**|  | 

### Return type

[**GatewayForward**](GatewayForward.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_reenroll_create**
> GatewayOperation cloud_gateways_reenroll_create(id, gateway_reenroll_request=gateway_reenroll_request)

Re-enroll the gateway (spec 8.1 step 6): its agent token is revoked and it restarts to enroll again.
Without the preview's revision, networks and servers, 409 with a fresh preview.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_operation import GatewayOperation
from pidginhost_sdk.models.gateway_reenroll_request import GatewayReenrollRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 'id_example' # str | 
    gateway_reenroll_request = pidginhost_sdk.GatewayReenrollRequest() # GatewayReenrollRequest |  (optional)

    try:
        api_response = api_instance.cloud_gateways_reenroll_create(id, gateway_reenroll_request=gateway_reenroll_request)
        print("The response of CloudApi->cloud_gateways_reenroll_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_reenroll_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **gateway_reenroll_request** | [**GatewayReenrollRequest**](GatewayReenrollRequest.md)|  | [optional] 

### Return type

[**GatewayOperation**](GatewayOperation.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  * Location - The cluster&#39;s encryption status resource, to poll for the outcome. <br>  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_retrieve**
> Gateway cloud_gateways_retrieve(id)

Manage gateways

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway import Gateway
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 'id_example' # str | 

    try:
        api_response = api_instance.cloud_gateways_retrieve(id)
        print("The response of CloudApi->cloud_gateways_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 

### Return type

[**Gateway**](Gateway.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_gateways_status_retrieve**
> GatewayStatus cloud_gateways_status_retrieve(id)

The gateway's state and the customer part of its agent's last report (spec 9.5).

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.gateway_status import GatewayStatus
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 'id_example' # str | 

    try:
        api_response = api_instance.cloud_gateways_status_retrieve(id)
        print("The response of CloudApi->cloud_gateways_status_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_gateways_status_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 

### Return type

[**GatewayStatus**](GatewayStatus.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_generations_list**
> List[HardwareGeneration] cloud_generations_list()

List hardware generations

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.hardware_generation import HardwareGeneration
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)

    try:
        # List hardware generations
        api_response = api_instance.cloud_generations_list()
        print("The response of CloudApi->cloud_generations_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_generations_list: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[HardwareGeneration]**](HardwareGeneration.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_generations_retrieve**
> HardwareGeneration cloud_generations_retrieve(slug)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.hardware_generation import HardwareGeneration
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    slug = 'slug_example' # str | 

    try:
        api_response = api_instance.cloud_generations_retrieve(slug)
        print("The response of CloudApi->cloud_generations_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_generations_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **str**|  | 

### Return type

[**HardwareGeneration**](HardwareGeneration.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_images_list**
> PaginatedOSImageList cloud_images_list(page=page)

List of available OS images

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_os_image_list import PaginatedOSImageList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_images_list(page=page)
        print("The response of CloudApi->cloud_images_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_images_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedOSImageList**](PaginatedOSImageList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_images_retrieve**
> OSImage cloud_images_retrieve(id)

List of available OS images

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.os_image import OSImage
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this operating system.

    try:
        api_response = api_instance.cloud_images_retrieve(id)
        print("The response of CloudApi->cloud_images_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_images_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this operating system. | 

### Return type

[**OSImage**](OSImage.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_ipv4_create**
> PublicIPv4 cloud_ipv4_create()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.public_ipv4 import PublicIPv4
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)

    try:
        api_response = api_instance.cloud_ipv4_create()
        print("The response of CloudApi->cloud_ipv4_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_ipv4_create: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**PublicIPv4**](PublicIPv4.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_ipv4_destroy**
> cloud_ipv4_destroy(id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this Public IPv4.

    try:
        api_instance.cloud_ipv4_destroy(id)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_ipv4_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this Public IPv4. | 

### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No response body |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_ipv4_detach_create**
> DetachIPv4Response cloud_ipv4_detach_create(id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.detach_ipv4_response import DetachIPv4Response
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this Public IPv4.

    try:
        api_response = api_instance.cloud_ipv4_detach_create(id)
        print("The response of CloudApi->cloud_ipv4_detach_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_ipv4_detach_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this Public IPv4. | 

### Return type

[**DetachIPv4Response**](DetachIPv4Response.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_ipv4_list**
> PaginatedPublicIPv4List cloud_ipv4_list(page=page)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_public_ipv4_list import PaginatedPublicIPv4List
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_ipv4_list(page=page)
        print("The response of CloudApi->cloud_ipv4_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_ipv4_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedPublicIPv4List**](PaginatedPublicIPv4List.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_ipv4_rdns_create**
> ReverseDNS cloud_ipv4_rdns_create(id, reverse_dns_request)

Get or update reverse DNS (PTR) for this IPv4 address.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.reverse_dns import ReverseDNS
from pidginhost_sdk.models.reverse_dns_request import ReverseDNSRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this Public IPv4.
    reverse_dns_request = pidginhost_sdk.ReverseDNSRequest() # ReverseDNSRequest | 

    try:
        api_response = api_instance.cloud_ipv4_rdns_create(id, reverse_dns_request)
        print("The response of CloudApi->cloud_ipv4_rdns_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_ipv4_rdns_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this Public IPv4. | 
 **reverse_dns_request** | [**ReverseDNSRequest**](ReverseDNSRequest.md)|  | 

### Return type

[**ReverseDNS**](ReverseDNS.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_ipv4_rdns_retrieve**
> ReverseDNS cloud_ipv4_rdns_retrieve(id)

Get or update reverse DNS (PTR) for this IPv4 address.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.reverse_dns import ReverseDNS
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this Public IPv4.

    try:
        api_response = api_instance.cloud_ipv4_rdns_retrieve(id)
        print("The response of CloudApi->cloud_ipv4_rdns_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_ipv4_rdns_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this Public IPv4. | 

### Return type

[**ReverseDNS**](ReverseDNS.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_ipv4_retrieve**
> PublicIPv4 cloud_ipv4_retrieve(id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.public_ipv4 import PublicIPv4
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this Public IPv4.

    try:
        api_response = api_instance.cloud_ipv4_retrieve(id)
        print("The response of CloudApi->cloud_ipv4_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_ipv4_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this Public IPv4. | 

### Return type

[**PublicIPv4**](PublicIPv4.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_ipv6_create**
> PublicIPv6 cloud_ipv6_create()

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.public_ipv6 import PublicIPv6
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)

    try:
        api_response = api_instance.cloud_ipv6_create()
        print("The response of CloudApi->cloud_ipv6_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_ipv6_create: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**PublicIPv6**](PublicIPv6.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_ipv6_destroy**
> cloud_ipv6_destroy(id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this Public IPv6.

    try:
        api_instance.cloud_ipv6_destroy(id)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_ipv6_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this Public IPv6. | 

### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No response body |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_ipv6_detach_create**
> DetachIPv6Response cloud_ipv6_detach_create(id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.detach_ipv6_response import DetachIPv6Response
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this Public IPv6.

    try:
        api_response = api_instance.cloud_ipv6_detach_create(id)
        print("The response of CloudApi->cloud_ipv6_detach_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_ipv6_detach_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this Public IPv6. | 

### Return type

[**DetachIPv6Response**](DetachIPv6Response.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_ipv6_list**
> PaginatedPublicIPv6List cloud_ipv6_list(page=page)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_public_ipv6_list import PaginatedPublicIPv6List
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_ipv6_list(page=page)
        print("The response of CloudApi->cloud_ipv6_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_ipv6_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedPublicIPv6List**](PaginatedPublicIPv6List.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_ipv6_rdns_create**
> ReverseDNS cloud_ipv6_rdns_create(id, reverse_dns_request)

Get or update reverse DNS (PTR) for this IPv6 address.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.reverse_dns import ReverseDNS
from pidginhost_sdk.models.reverse_dns_request import ReverseDNSRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this Public IPv6.
    reverse_dns_request = pidginhost_sdk.ReverseDNSRequest() # ReverseDNSRequest | 

    try:
        api_response = api_instance.cloud_ipv6_rdns_create(id, reverse_dns_request)
        print("The response of CloudApi->cloud_ipv6_rdns_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_ipv6_rdns_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this Public IPv6. | 
 **reverse_dns_request** | [**ReverseDNSRequest**](ReverseDNSRequest.md)|  | 

### Return type

[**ReverseDNS**](ReverseDNS.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_ipv6_rdns_retrieve**
> ReverseDNS cloud_ipv6_rdns_retrieve(id)

Get or update reverse DNS (PTR) for this IPv6 address.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.reverse_dns import ReverseDNS
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this Public IPv6.

    try:
        api_response = api_instance.cloud_ipv6_rdns_retrieve(id)
        print("The response of CloudApi->cloud_ipv6_rdns_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_ipv6_rdns_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this Public IPv6. | 

### Return type

[**ReverseDNS**](ReverseDNS.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_ipv6_retrieve**
> PublicIPv6 cloud_ipv6_retrieve(id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.public_ipv6 import PublicIPv6
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this Public IPv6.

    try:
        api_response = api_instance.cloud_ipv6_retrieve(id)
        print("The response of CloudApi->cloud_ipv6_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_ipv6_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this Public IPv6. | 

### Return type

[**PublicIPv6**](PublicIPv6.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_private_networks_add_server_create**
> AddServerResponse cloud_private_networks_add_server_create(id, private_network_add_host_request)

Manage private networks

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.add_server_response import AddServerResponse
from pidginhost_sdk.models.private_network_add_host_request import PrivateNetworkAddHostRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this private network.
    private_network_add_host_request = pidginhost_sdk.PrivateNetworkAddHostRequest() # PrivateNetworkAddHostRequest | 

    try:
        api_response = api_instance.cloud_private_networks_add_server_create(id, private_network_add_host_request)
        print("The response of CloudApi->cloud_private_networks_add_server_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_private_networks_add_server_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this private network. | 
 **private_network_add_host_request** | [**PrivateNetworkAddHostRequest**](PrivateNetworkAddHostRequest.md)|  | 

### Return type

[**AddServerResponse**](AddServerResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_private_networks_apply_route_create**
> GatewayOperation cloud_private_networks_apply_route_create(id, apply_route_request)

Re-render the named servers' routes and reboot them (spec 6.3); naming a server acknowledges its reboot.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.apply_route_request import ApplyRouteRequest
from pidginhost_sdk.models.gateway_operation import GatewayOperation
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | 
    apply_route_request = pidginhost_sdk.ApplyRouteRequest() # ApplyRouteRequest | 

    try:
        api_response = api_instance.cloud_private_networks_apply_route_create(id, apply_route_request)
        print("The response of CloudApi->cloud_private_networks_apply_route_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_private_networks_apply_route_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **apply_route_request** | [**ApplyRouteRequest**](ApplyRouteRequest.md)|  | 

### Return type

[**GatewayOperation**](GatewayOperation.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  * Location - The cluster&#39;s encryption status resource, to poll for the outcome. <br>  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_private_networks_create**
> PrivateNetwork cloud_private_networks_create(private_network_request)

Manage private networks

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.private_network import PrivateNetwork
from pidginhost_sdk.models.private_network_request import PrivateNetworkRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    private_network_request = pidginhost_sdk.PrivateNetworkRequest() # PrivateNetworkRequest | 

    try:
        api_response = api_instance.cloud_private_networks_create(private_network_request)
        print("The response of CloudApi->cloud_private_networks_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_private_networks_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **private_network_request** | [**PrivateNetworkRequest**](PrivateNetworkRequest.md)|  | 

### Return type

[**PrivateNetwork**](PrivateNetwork.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_private_networks_destroy**
> cloud_private_networks_destroy(id)

Manage private networks

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this private network.

    try:
        api_instance.cloud_private_networks_destroy(id)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_private_networks_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this private network. | 

### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No response body |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_private_networks_list**
> PaginatedPrivateNetworkList cloud_private_networks_list(page=page)

Manage private networks

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_private_network_list import PaginatedPrivateNetworkList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_private_networks_list(page=page)
        print("The response of CloudApi->cloud_private_networks_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_private_networks_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedPrivateNetworkList**](PaginatedPrivateNetworkList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_private_networks_partial_update**
> PrivateNetwork cloud_private_networks_partial_update(id, patched_private_network_update_request=patched_private_network_update_request)

Manage private networks

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.patched_private_network_update_request import PatchedPrivateNetworkUpdateRequest
from pidginhost_sdk.models.private_network import PrivateNetwork
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this private network.
    patched_private_network_update_request = pidginhost_sdk.PatchedPrivateNetworkUpdateRequest() # PatchedPrivateNetworkUpdateRequest |  (optional)

    try:
        api_response = api_instance.cloud_private_networks_partial_update(id, patched_private_network_update_request=patched_private_network_update_request)
        print("The response of CloudApi->cloud_private_networks_partial_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_private_networks_partial_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this private network. | 
 **patched_private_network_update_request** | [**PatchedPrivateNetworkUpdateRequest**](PatchedPrivateNetworkUpdateRequest.md)|  | [optional] 

### Return type

[**PrivateNetwork**](PrivateNetwork.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_private_networks_remove_server_create**
> RemoveServerResponse cloud_private_networks_remove_server_create(id, private_network_remove_host_request)

Manage private networks

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.private_network_remove_host_request import PrivateNetworkRemoveHostRequest
from pidginhost_sdk.models.remove_server_response import RemoveServerResponse
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this private network.
    private_network_remove_host_request = pidginhost_sdk.PrivateNetworkRemoveHostRequest() # PrivateNetworkRemoveHostRequest | 

    try:
        api_response = api_instance.cloud_private_networks_remove_server_create(id, private_network_remove_host_request)
        print("The response of CloudApi->cloud_private_networks_remove_server_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_private_networks_remove_server_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this private network. | 
 **private_network_remove_host_request** | [**PrivateNetworkRemoveHostRequest**](PrivateNetworkRemoveHostRequest.md)|  | 

### Return type

[**RemoveServerResponse**](RemoveServerResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_private_networks_retrieve**
> PrivateNetwork cloud_private_networks_retrieve(id)

Manage private networks

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.private_network import PrivateNetwork
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this private network.

    try:
        api_response = api_instance.cloud_private_networks_retrieve(id)
        print("The response of CloudApi->cloud_private_networks_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_private_networks_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this private network. | 

### Return type

[**PrivateNetwork**](PrivateNetwork.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_private_networks_route_status_retrieve**
> RouteStatus cloud_private_networks_route_status_retrieve(id)

Each server's default route against the spec 6.2 rule, read from Proxmox, and the network's route applies.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.route_status import RouteStatus
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | 

    try:
        api_response = api_instance.cloud_private_networks_route_status_retrieve(id)
        print("The response of CloudApi->cloud_private_networks_route_status_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_private_networks_route_status_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**RouteStatus**](RouteStatus.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_private_networks_update**
> PrivateNetwork cloud_private_networks_update(id, private_network_update_request=private_network_update_request)

Manage private networks

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.private_network import PrivateNetwork
from pidginhost_sdk.models.private_network_update_request import PrivateNetworkUpdateRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this private network.
    private_network_update_request = pidginhost_sdk.PrivateNetworkUpdateRequest() # PrivateNetworkUpdateRequest |  (optional)

    try:
        api_response = api_instance.cloud_private_networks_update(id, private_network_update_request=private_network_update_request)
        print("The response of CloudApi->cloud_private_networks_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_private_networks_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this private network. | 
 **private_network_update_request** | [**PrivateNetworkUpdateRequest**](PrivateNetworkUpdateRequest.md)|  | [optional] 

### Return type

[**PrivateNetwork**](PrivateNetwork.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_server_packages_by_generation_retrieve**
> Dict[str, List[GenerationPackage]] cloud_server_packages_by_generation_retrieve()

List the packages of every hardware generation with their prices, keyed by generation slug.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.generation_package import GenerationPackage
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)

    try:
        api_response = api_instance.cloud_server_packages_by_generation_retrieve()
        print("The response of CloudApi->cloud_server_packages_by_generation_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_server_packages_by_generation_retrieve: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

**Dict[str, List[GenerationPackage]]**

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_server_packages_list**
> PaginatedServerProductList cloud_server_packages_list(generation=generation, page=page)

List of available server products

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_server_product_list import PaginatedServerProductList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    generation = 'generation_example' # str | Filter packages available on the given hardware generation (slug). Excludes free-tier-only packages when the generation is not free-tier eligible. (optional)
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_server_packages_list(generation=generation, page=page)
        print("The response of CloudApi->cloud_server_packages_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_server_packages_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **generation** | **str**| Filter packages available on the given hardware generation (slug). Excludes free-tier-only packages when the generation is not free-tier eligible. | [optional] 
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedServerProductList**](PaginatedServerProductList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_server_packages_retrieve**
> ServerProduct cloud_server_packages_retrieve(id)

List of available server products

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.server_product import ServerProduct
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this metered product.

    try:
        api_response = api_instance.cloud_server_packages_retrieve(id)
        print("The response of CloudApi->cloud_server_packages_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_server_packages_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this metered product. | 

### Return type

[**ServerProduct**](ServerProduct.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_activity_retrieve**
> ActivityLogResponse cloud_servers_activity_retrieve(id)

Get activity log for a server.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.activity_log_response import ActivityLogResponse
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.

    try:
        api_response = api_instance.cloud_servers_activity_retrieve(id)
        print("The response of CloudApi->cloud_servers_activity_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_activity_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 

### Return type

[**ActivityLogResponse**](ActivityLogResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_attach_ipv4_create**
> AttachIPv4Response cloud_servers_attach_ipv4_create(id, attach_ipv4_request)

Attach IPv4 address to server. The first attach lands on the primary NIC; subsequent attaches add a new secondary NIC carrying just that IPv4. The address is written to the machine's network configuration, which the guest OS only reads while booting: a running server answers `reboot_required: true` and stays unreachable on that address until it is restarted. Send `reboot: true` to have the restart issued here.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.attach_ipv4_request import AttachIPv4Request
from pidginhost_sdk.models.attach_ipv4_response import AttachIPv4Response
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.
    attach_ipv4_request = pidginhost_sdk.AttachIPv4Request() # AttachIPv4Request | 

    try:
        api_response = api_instance.cloud_servers_attach_ipv4_create(id, attach_ipv4_request)
        print("The response of CloudApi->cloud_servers_attach_ipv4_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_attach_ipv4_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 
 **attach_ipv4_request** | [**AttachIPv4Request**](AttachIPv4Request.md)|  | 

### Return type

[**AttachIPv4Response**](AttachIPv4Response.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_attach_ipv6_create**
> AttachIPv6Response cloud_servers_attach_ipv6_create(id, attach_ipv6_request)

Attach IPv6 address to server. Like IPv4, the address is written to the machine's network configuration and the guest OS reads it while booting: a running server answers `reboot_required: true` until it is restarted. Send `reboot: true` to have the restart issued here.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.attach_ipv6_request import AttachIPv6Request
from pidginhost_sdk.models.attach_ipv6_response import AttachIPv6Response
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.
    attach_ipv6_request = pidginhost_sdk.AttachIPv6Request() # AttachIPv6Request | 

    try:
        api_response = api_instance.cloud_servers_attach_ipv6_create(id, attach_ipv6_request)
        print("The response of CloudApi->cloud_servers_attach_ipv6_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_attach_ipv6_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 
 **attach_ipv6_request** | [**AttachIPv6Request**](AttachIPv6Request.md)|  | 

### Return type

[**AttachIPv6Response**](AttachIPv6Response.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_boot_isos_list**
> List[BootISO] cloud_servers_boot_isos_list(id)

List the ISO catalog entries visible to this user and their package compatibility.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.boot_iso import BootISO
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.

    try:
        api_response = api_instance.cloud_servers_boot_isos_list(id)
        print("The response of CloudApi->cloud_servers_boot_isos_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_boot_isos_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 

### Return type

[**List[BootISO]**](BootISO.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_console_create**
> ConsoleToken cloud_servers_console_create(id)

Get a VNC console token for browser-based access.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.console_token import ConsoleToken
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.

    try:
        api_response = api_instance.cloud_servers_console_create(id)
        print("The response of CloudApi->cloud_servers_console_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_console_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 

### Return type

[**ConsoleToken**](ConsoleToken.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_create**
> ServerAddResponse cloud_servers_create(server_add_request)

Create new server

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.server_add_request import ServerAddRequest
from pidginhost_sdk.models.server_add_response import ServerAddResponse
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    server_add_request = pidginhost_sdk.ServerAddRequest() # ServerAddRequest | 

    try:
        api_response = api_instance.cloud_servers_create(server_add_request)
        print("The response of CloudApi->cloud_servers_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **server_add_request** | [**ServerAddRequest**](ServerAddRequest.md)|  | 

### Return type

[**ServerAddResponse**](ServerAddResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_destroy**
> cloud_servers_destroy(id)

Cloud servers

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.

    try:
        api_instance.cloud_servers_destroy(id)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 

### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No response body |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_destroy_protection_create**
> DestroyProtectionResponse cloud_servers_destroy_protection_create(id, destroy_protection_request)

Enable or disable destroy protection.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.destroy_protection_request import DestroyProtectionRequest
from pidginhost_sdk.models.destroy_protection_response import DestroyProtectionResponse
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.
    destroy_protection_request = pidginhost_sdk.DestroyProtectionRequest() # DestroyProtectionRequest | 

    try:
        api_response = api_instance.cloud_servers_destroy_protection_create(id, destroy_protection_request)
        print("The response of CloudApi->cloud_servers_destroy_protection_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_destroy_protection_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 
 **destroy_protection_request** | [**DestroyProtectionRequest**](DestroyProtectionRequest.md)|  | 

### Return type

[**DestroyProtectionResponse**](DestroyProtectionResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_detach_ipv4_create**
> ServerDetachIPv4Response cloud_servers_detach_ipv4_create(id, ipv4=ipv4)

Detach IPv4 from server. Without `ipv4`, the primary NIC's IPv4 is detached. Pass `ipv4=<id|slug>` to target a specific attached address (required when the server has more than one IPv4).

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.server_detach_ipv4_response import ServerDetachIPv4Response
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.
    ipv4 = 'ipv4_example' # str | ID or slug of the IPv4 address to detach. (optional)

    try:
        api_response = api_instance.cloud_servers_detach_ipv4_create(id, ipv4=ipv4)
        print("The response of CloudApi->cloud_servers_detach_ipv4_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_detach_ipv4_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 
 **ipv4** | **str**| ID or slug of the IPv4 address to detach. | [optional] 

### Return type

[**ServerDetachIPv4Response**](ServerDetachIPv4Response.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_detach_ipv6_create**
> DetachIPv6 cloud_servers_detach_ipv6_create(id)

Detach IPv6 from server

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.detach_ipv6 import DetachIPv6
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.

    try:
        api_response = api_instance.cloud_servers_detach_ipv6_create(id)
        print("The response of CloudApi->cloud_servers_detach_ipv6_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_detach_ipv6_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 

### Return type

[**DetachIPv6**](DetachIPv6.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_list**
> PaginatedServerList cloud_servers_list(page=page)

Cloud servers

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_server_list import PaginatedServerList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_servers_list(page=page)
        print("The response of CloudApi->cloud_servers_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedServerList**](PaginatedServerList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_modify_generation_create**
> ServerGenerationResponse cloud_servers_modify_generation_create(id, server_generation_upgrade_request)

Move a server from shared to dedicated vCPUs, keeping its package. A running server stays online while it moves, then restarts once. The new price applies after the move. This cannot be reversed.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.server_generation_response import ServerGenerationResponse
from pidginhost_sdk.models.server_generation_upgrade_request import ServerGenerationUpgradeRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.
    server_generation_upgrade_request = pidginhost_sdk.ServerGenerationUpgradeRequest() # ServerGenerationUpgradeRequest | 

    try:
        api_response = api_instance.cloud_servers_modify_generation_create(id, server_generation_upgrade_request)
        print("The response of CloudApi->cloud_servers_modify_generation_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_modify_generation_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 
 **server_generation_upgrade_request** | [**ServerGenerationUpgradeRequest**](ServerGenerationUpgradeRequest.md)|  | 

### Return type

[**ServerGenerationResponse**](ServerGenerationResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_modify_package_create**
> ServerUpgradeResponse cloud_servers_modify_package_create(id, server_product_upgrade_request)

Modify server package: downgrade available only for packages with the same disk size.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.server_product_upgrade_request import ServerProductUpgradeRequest
from pidginhost_sdk.models.server_upgrade_response import ServerUpgradeResponse
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.
    server_product_upgrade_request = pidginhost_sdk.ServerProductUpgradeRequest() # ServerProductUpgradeRequest | 

    try:
        api_response = api_instance.cloud_servers_modify_package_create(id, server_product_upgrade_request)
        print("The response of CloudApi->cloud_servers_modify_package_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_modify_package_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 
 **server_product_upgrade_request** | [**ServerProductUpgradeRequest**](ServerProductUpgradeRequest.md)|  | 

### Return type

[**ServerUpgradeResponse**](ServerUpgradeResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_monitoring_events_list**
> PaginatedMonitoringEventList cloud_servers_monitoring_events_list(id, page=page)

List this server's monitoring alerts, newest first.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_monitoring_event_list import PaginatedMonitoringEventList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_servers_monitoring_events_list(id, page=page)
        print("The response of CloudApi->cloud_servers_monitoring_events_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_monitoring_events_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedMonitoringEventList**](PaginatedMonitoringEventList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_monitoring_retrieve**
> ServerMonitoring cloud_servers_monitoring_retrieve(id)

Show whether monitoring alerts are on for this server and its usage alert thresholds.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.server_monitoring import ServerMonitoring
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.

    try:
        api_response = api_instance.cloud_servers_monitoring_retrieve(id)
        print("The response of CloudApi->cloud_servers_monitoring_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_monitoring_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 

### Return type

[**ServerMonitoring**](ServerMonitoring.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_monitoring_update**
> ServerMonitoring cloud_servers_monitoring_update(id, server_monitoring_request)

Turn monitoring alerts on or off and set usage alert thresholds. Omitted thresholds stay as they are; turning monitoring off clears them. Only an active server can change it.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.server_monitoring import ServerMonitoring
from pidginhost_sdk.models.server_monitoring_request import ServerMonitoringRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.
    server_monitoring_request = pidginhost_sdk.ServerMonitoringRequest() # ServerMonitoringRequest | 

    try:
        api_response = api_instance.cloud_servers_monitoring_update(id, server_monitoring_request)
        print("The response of CloudApi->cloud_servers_monitoring_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_monitoring_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 
 **server_monitoring_request** | [**ServerMonitoringRequest**](ServerMonitoringRequest.md)|  | 

### Return type

[**ServerMonitoring**](ServerMonitoring.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_partial_update**
> ServerDetail cloud_servers_partial_update(id, patched_server_detail_request=patched_server_detail_request)

Cloud servers

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.patched_server_detail_request import PatchedServerDetailRequest
from pidginhost_sdk.models.server_detail import ServerDetail
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.
    patched_server_detail_request = pidginhost_sdk.PatchedServerDetailRequest() # PatchedServerDetailRequest |  (optional)

    try:
        api_response = api_instance.cloud_servers_partial_update(id, patched_server_detail_request=patched_server_detail_request)
        print("The response of CloudApi->cloud_servers_partial_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_partial_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 
 **patched_server_detail_request** | [**PatchedServerDetailRequest**](PatchedServerDetailRequest.md)|  | [optional] 

### Return type

[**ServerDetail**](ServerDetail.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_power_management_create**
> PowerManagement cloud_servers_power_management_create(id, power_management_request)

Queue a power action and return the state observed before queueing. If the state cannot be read, the action is refused with HTTP 503.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.power_management import PowerManagement
from pidginhost_sdk.models.power_management_request import PowerManagementRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.
    power_management_request = pidginhost_sdk.PowerManagementRequest() # PowerManagementRequest | 

    try:
        api_response = api_instance.cloud_servers_power_management_create(id, power_management_request)
        print("The response of CloudApi->cloud_servers_power_management_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_power_management_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 
 **power_management_request** | [**PowerManagementRequest**](PowerManagementRequest.md)|  | 

### Return type

[**PowerManagement**](PowerManagement.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_power_management_retrieve**
> PowerManagement cloud_servers_power_management_retrieve(id)

Read the server's power state and the reason if it is unavailable.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.power_management import PowerManagement
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.

    try:
        api_response = api_instance.cloud_servers_power_management_retrieve(id)
        print("The response of CloudApi->cloud_servers_power_management_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_power_management_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 

### Return type

[**PowerManagement**](PowerManagement.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_public_interface_create**
> PublicInterface cloud_servers_public_interface_create(id, public_interface_request=public_interface_request)

Public interface

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.public_interface import PublicInterface
from pidginhost_sdk.models.public_interface_request import PublicInterfaceRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.
    public_interface_request = pidginhost_sdk.PublicInterfaceRequest() # PublicInterfaceRequest |  (optional)

    try:
        api_response = api_instance.cloud_servers_public_interface_create(id, public_interface_request=public_interface_request)
        print("The response of CloudApi->cloud_servers_public_interface_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_public_interface_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 
 **public_interface_request** | [**PublicInterfaceRequest**](PublicInterfaceRequest.md)|  | [optional] 

### Return type

[**PublicInterface**](PublicInterface.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_public_interface_destroy**
> cloud_servers_public_interface_destroy(id)

Public interface

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.

    try:
        api_instance.cloud_servers_public_interface_destroy(id)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_public_interface_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 

### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No response body |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_public_interface_retrieve**
> PublicInterface cloud_servers_public_interface_retrieve(id)

Public interface

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.public_interface import PublicInterface
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.

    try:
        api_response = api_instance.cloud_servers_public_interface_retrieve(id)
        print("The response of CloudApi->cloud_servers_public_interface_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_public_interface_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 

### Return type

[**PublicInterface**](PublicInterface.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_rescue_enter_create**
> RescueEnterQueued cloud_servers_rescue_enter_create(id, iso_boot_request=iso_boot_request)

Boot the server from the default rescue image or a catalog ISO. The server is powered off first; use the console to complete the repair or installation. Not available for HA servers.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.iso_boot_request import IsoBootRequest
from pidginhost_sdk.models.rescue_enter_queued import RescueEnterQueued
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.
    iso_boot_request = pidginhost_sdk.IsoBootRequest() # IsoBootRequest |  (optional)

    try:
        api_response = api_instance.cloud_servers_rescue_enter_create(id, iso_boot_request=iso_boot_request)
        print("The response of CloudApi->cloud_servers_rescue_enter_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_rescue_enter_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 
 **iso_boot_request** | [**IsoBootRequest**](IsoBootRequest.md)|  | [optional] 

### Return type

[**RescueEnterQueued**](RescueEnterQueued.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_rescue_exit_create**
> RescueExitQueued cloud_servers_rescue_exit_create(id)

Exit rescue mode: detach the rescue ISO, restore the original boot order, and boot normally.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.rescue_exit_queued import RescueExitQueued
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.

    try:
        api_response = api_instance.cloud_servers_rescue_exit_create(id)
        print("The response of CloudApi->cloud_servers_rescue_exit_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_rescue_exit_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 

### Return type

[**RescueExitQueued**](RescueExitQueued.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_retrieve**
> ServerDetail cloud_servers_retrieve(id)

Cloud servers

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.server_detail import ServerDetail
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.

    try:
        api_response = api_instance.cloud_servers_retrieve(id)
        print("The response of CloudApi->cloud_servers_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 

### Return type

[**ServerDetail**](ServerDetail.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_retry_provision_create**
> RetryProvision cloud_servers_retry_provision_create(id)

Retry provision in case of a failed server

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.retry_provision import RetryProvision
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.

    try:
        api_response = api_instance.cloud_servers_retry_provision_create(id)
        print("The response of CloudApi->cloud_servers_retry_provision_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_retry_provision_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 

### Return type

[**RetryProvision**](RetryProvision.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_snapshots_create**
> SnapshotCreateQueued cloud_servers_snapshots_create(id, snapshot_create_request)

Cloud servers

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.snapshot_create_queued import SnapshotCreateQueued
from pidginhost_sdk.models.snapshot_create_request import SnapshotCreateRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.
    snapshot_create_request = pidginhost_sdk.SnapshotCreateRequest() # SnapshotCreateRequest | 

    try:
        api_response = api_instance.cloud_servers_snapshots_create(id, snapshot_create_request)
        print("The response of CloudApi->cloud_servers_snapshots_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_snapshots_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 
 **snapshot_create_request** | [**SnapshotCreateRequest**](SnapshotCreateRequest.md)|  | 

### Return type

[**SnapshotCreateQueued**](SnapshotCreateQueued.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_snapshots_destroy**
> SnapshotDeleteQueued cloud_servers_snapshots_destroy(id, snapshot_name)

Delete a snapshot.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.snapshot_delete_queued import SnapshotDeleteQueued
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.
    snapshot_name = 'snapshot_name_example' # str | 

    try:
        api_response = api_instance.cloud_servers_snapshots_destroy(id, snapshot_name)
        print("The response of CloudApi->cloud_servers_snapshots_destroy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_snapshots_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 
 **snapshot_name** | **str**|  | 

### Return type

[**SnapshotDeleteQueued**](SnapshotDeleteQueued.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_snapshots_list**
> List[Snapshot] cloud_servers_snapshots_list(id)

List snapshots for this server or queue a new snapshot.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.snapshot import Snapshot
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.

    try:
        api_response = api_instance.cloud_servers_snapshots_list(id)
        print("The response of CloudApi->cloud_servers_snapshots_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_snapshots_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 

### Return type

[**List[Snapshot]**](Snapshot.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_snapshots_rollback_create**
> SnapshotRollbackQueued cloud_servers_snapshots_rollback_create(id, snapshot_name)

Rollback the server to a specific snapshot.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.snapshot_rollback_queued import SnapshotRollbackQueued
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.
    snapshot_name = 'snapshot_name_example' # str | 

    try:
        api_response = api_instance.cloud_servers_snapshots_rollback_create(id, snapshot_name)
        print("The response of CloudApi->cloud_servers_snapshots_rollback_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_snapshots_rollback_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 
 **snapshot_name** | **str**|  | 

### Return type

[**SnapshotRollbackQueued**](SnapshotRollbackQueued.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_traffic_retrieve**
> ServerTrafficResponse cloud_servers_traffic_retrieve(id)

Get this month's traffic usage for a server.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.server_traffic_response import ServerTrafficResponse
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.

    try:
        api_response = api_instance.cloud_servers_traffic_retrieve(id)
        print("The response of CloudApi->cloud_servers_traffic_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_traffic_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 

### Return type

[**ServerTrafficResponse**](ServerTrafficResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_update**
> ServerDetail cloud_servers_update(id, server_detail_request=server_detail_request)

Cloud servers

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.server_detail import ServerDetail
from pidginhost_sdk.models.server_detail_request import ServerDetailRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.
    server_detail_request = pidginhost_sdk.ServerDetailRequest() # ServerDetailRequest |  (optional)

    try:
        api_response = api_instance.cloud_servers_update(id, server_detail_request=server_detail_request)
        print("The response of CloudApi->cloud_servers_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 
 **server_detail_request** | [**ServerDetailRequest**](ServerDetailRequest.md)|  | [optional] 

### Return type

[**ServerDetail**](ServerDetail.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_usage_retrieve**
> ServerUsageResponse cloud_servers_usage_retrieve(id)

Get current resource usage for a server.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.server_usage_response import ServerUsageResponse
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this virtual machine.

    try:
        api_response = api_instance.cloud_servers_usage_retrieve(id)
        print("The response of CloudApi->cloud_servers_usage_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_usage_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this virtual machine. | 

### Return type

[**ServerUsageResponse**](ServerUsageResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_volumes_create**
> Volume cloud_servers_volumes_create(server_id, volume_request)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.volume import Volume
from pidginhost_sdk.models.volume_request import VolumeRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    server_id = 'server_id_example' # str | 
    volume_request = pidginhost_sdk.VolumeRequest() # VolumeRequest | 

    try:
        api_response = api_instance.cloud_servers_volumes_create(server_id, volume_request)
        print("The response of CloudApi->cloud_servers_volumes_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_volumes_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **server_id** | **str**|  | 
 **volume_request** | [**VolumeRequest**](VolumeRequest.md)|  | 

### Return type

[**Volume**](Volume.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_volumes_destroy**
> cloud_servers_volumes_destroy(server_id, volume_id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    server_id = 'server_id_example' # str | 
    volume_id = 'volume_id_example' # str | 

    try:
        api_instance.cloud_servers_volumes_destroy(server_id, volume_id)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_volumes_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **server_id** | **str**|  | 
 **volume_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No response body |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_volumes_list**
> List[Volume] cloud_servers_volumes_list(server_id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.volume import Volume
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    server_id = 'server_id_example' # str | 

    try:
        api_response = api_instance.cloud_servers_volumes_list(server_id)
        print("The response of CloudApi->cloud_servers_volumes_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_volumes_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **server_id** | **str**|  | 

### Return type

[**List[Volume]**](Volume.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_volumes_partial_update**
> Volume cloud_servers_volumes_partial_update(server_id, volume_id, patched_volume_update_request=patched_volume_update_request)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.patched_volume_update_request import PatchedVolumeUpdateRequest
from pidginhost_sdk.models.volume import Volume
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    server_id = 'server_id_example' # str | 
    volume_id = 'volume_id_example' # str | 
    patched_volume_update_request = pidginhost_sdk.PatchedVolumeUpdateRequest() # PatchedVolumeUpdateRequest |  (optional)

    try:
        api_response = api_instance.cloud_servers_volumes_partial_update(server_id, volume_id, patched_volume_update_request=patched_volume_update_request)
        print("The response of CloudApi->cloud_servers_volumes_partial_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_volumes_partial_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **server_id** | **str**|  | 
 **volume_id** | **str**|  | 
 **patched_volume_update_request** | [**PatchedVolumeUpdateRequest**](PatchedVolumeUpdateRequest.md)|  | [optional] 

### Return type

[**Volume**](Volume.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_volumes_retrieve**
> Volume cloud_servers_volumes_retrieve(server_id, volume_id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.volume import Volume
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    server_id = 'server_id_example' # str | 
    volume_id = 'volume_id_example' # str | 

    try:
        api_response = api_instance.cloud_servers_volumes_retrieve(server_id, volume_id)
        print("The response of CloudApi->cloud_servers_volumes_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_volumes_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **server_id** | **str**|  | 
 **volume_id** | **str**|  | 

### Return type

[**Volume**](Volume.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_servers_volumes_update**
> Volume cloud_servers_volumes_update(server_id, volume_id, volume_update_request)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.volume import Volume
from pidginhost_sdk.models.volume_update_request import VolumeUpdateRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    server_id = 'server_id_example' # str | 
    volume_id = 'volume_id_example' # str | 
    volume_update_request = pidginhost_sdk.VolumeUpdateRequest() # VolumeUpdateRequest | 

    try:
        api_response = api_instance.cloud_servers_volumes_update(server_id, volume_id, volume_update_request)
        print("The response of CloudApi->cloud_servers_volumes_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_servers_volumes_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **server_id** | **str**|  | 
 **volume_id** | **str**|  | 
 **volume_update_request** | [**VolumeUpdateRequest**](VolumeUpdateRequest.md)|  | 

### Return type

[**Volume**](Volume.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_storage_products_list**
> PaginatedStorageProductList cloud_storage_products_list(page=page)

List of available storage products

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_storage_product_list import PaginatedStorageProductList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    page = 56 # int | A page number within the paginated result set. (optional)

    try:
        api_response = api_instance.cloud_storage_products_list(page=page)
        print("The response of CloudApi->cloud_storage_products_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_storage_products_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| A page number within the paginated result set. | [optional] 

### Return type

[**PaginatedStorageProductList**](PaginatedStorageProductList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_storage_products_retrieve**
> StorageProduct cloud_storage_products_retrieve(id)

List of available storage products

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.storage_product import StorageProduct
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this metered product.

    try:
        api_response = api_instance.cloud_storage_products_retrieve(id)
        print("The response of CloudApi->cloud_storage_products_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_storage_products_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this metered product. | 

### Return type

[**StorageProduct**](StorageProduct.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_volumes_attach_create**
> AttachVolume cloud_volumes_attach_create(id, attach_volume_request)

Attach existing volume to a server

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.attach_volume import AttachVolume
from pidginhost_sdk.models.attach_volume_request import AttachVolumeRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this storage.
    attach_volume_request = pidginhost_sdk.AttachVolumeRequest() # AttachVolumeRequest | 

    try:
        api_response = api_instance.cloud_volumes_attach_create(id, attach_volume_request)
        print("The response of CloudApi->cloud_volumes_attach_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_volumes_attach_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this storage. | 
 **attach_volume_request** | [**AttachVolumeRequest**](AttachVolumeRequest.md)|  | 

### Return type

[**AttachVolume**](AttachVolume.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_volumes_destroy**
> cloud_volumes_destroy(id)

Volumes management

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this storage.

    try:
        api_instance.cloud_volumes_destroy(id)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_volumes_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this storage. | 

### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No response body |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_volumes_detach_create**
> DetachVolume cloud_volumes_detach_create(id)

Detach volume from server

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.detach_volume import DetachVolume
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this storage.

    try:
        api_response = api_instance.cloud_volumes_detach_create(id)
        print("The response of CloudApi->cloud_volumes_detach_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_volumes_detach_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this storage. | 

### Return type

[**DetachVolume**](DetachVolume.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_volumes_list**
> List[Volume] cloud_volumes_list()

Volumes management

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.volume import Volume
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)

    try:
        api_response = api_instance.cloud_volumes_list()
        print("The response of CloudApi->cloud_volumes_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_volumes_list: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[Volume]**](Volume.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_volumes_partial_update**
> Volume cloud_volumes_partial_update(id, patched_volume_update_request=patched_volume_update_request)

Volumes management

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.patched_volume_update_request import PatchedVolumeUpdateRequest
from pidginhost_sdk.models.volume import Volume
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this storage.
    patched_volume_update_request = pidginhost_sdk.PatchedVolumeUpdateRequest() # PatchedVolumeUpdateRequest |  (optional)

    try:
        api_response = api_instance.cloud_volumes_partial_update(id, patched_volume_update_request=patched_volume_update_request)
        print("The response of CloudApi->cloud_volumes_partial_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_volumes_partial_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this storage. | 
 **patched_volume_update_request** | [**PatchedVolumeUpdateRequest**](PatchedVolumeUpdateRequest.md)|  | [optional] 

### Return type

[**Volume**](Volume.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_volumes_retrieve**
> Volume cloud_volumes_retrieve(id)

Volumes management

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.volume import Volume
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this storage.

    try:
        api_response = api_instance.cloud_volumes_retrieve(id)
        print("The response of CloudApi->cloud_volumes_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_volumes_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this storage. | 

### Return type

[**Volume**](Volume.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cloud_volumes_update**
> Volume cloud_volumes_update(id, volume_update_request)

Volumes management

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.volume import Volume
from pidginhost_sdk.models.volume_update_request import VolumeUpdateRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.CloudApi(api_client)
    id = 56 # int | A unique integer value identifying this storage.
    volume_update_request = pidginhost_sdk.VolumeUpdateRequest() # VolumeUpdateRequest | 

    try:
        api_response = api_instance.cloud_volumes_update(id, volume_update_request)
        print("The response of CloudApi->cloud_volumes_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CloudApi->cloud_volumes_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this storage. | 
 **volume_update_request** | [**VolumeUpdateRequest**](VolumeUpdateRequest.md)|  | 

### Return type

[**Volume**](Volume.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

