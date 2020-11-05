# Access Control Lists

## Standard

Make List: ip access-list standard name_of_list

Rules: permit/deny ip_address wildcard_mask

## Extended 

Make List: permit/deny ip_address wildcard_mask

## Rules: 
### Format:
**permit/deny protocol source_ip wc_mask dst_ip wc_mask (port)**
Examples:
* deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1 (IP Based)
* permit ip any any (Allow All)
* permit tcp any 192.168.20.201 0.0.0.255 eq 80 (TCP protocol)
* permit tcp any 192.168.20.201 0.0.0.255 eq 80(Allows response for prior rule)

## To assign to interface:
interface [desired interface] 
ip access-group [Name]  in