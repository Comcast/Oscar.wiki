### TLV Dictionary Editing

To add TLVs to the dictionary we recommend using an editor such as [DB Browser for SQLite] (http://sqlitebrowser.org/).


#### Editing
TLV_NAME
* The name be any Alpha Numeric character with the following Restrictions
* MUST be one word, No Spaces
* Can have the combination of the following
* Aa-Zz, 0-9, - 

#### DataType Selection
DATA_TYPE_INTEGER 					"integer"							
DATA_TYPE_STRING 					"string"								
DATA_TYPE_STRING_BITS 				"string_bits"						
DATA_TYPE_STRING_NULL_TERMINATED 	"string_null_terminated"				
DATA_TYPE_BYTE_ARRAY 				"byte_array"							
DATA_TYPE_DOUBLE_BYTE_ARRAY 		"double_byte_array"				
DATA_TYPE_MULTI_TLV_BYTE_ARRAY 		"multi_tlv_byte_array"				
DATA_TYPE_OID 						"oid"
									
	Snmp11 docsDevNmAccessIp.1 IpAddress "0.0.0.0"; 

DATA_TYPE_OID_ASN1_OBJECT_6 		"oid_asn1_object6"

	 SNMPv3NotificationReceiver	{
		 SNMPv3NRFilteringParameters 1.3.6;	 /* TLV: [38.6]*/
	}
			
DATA_TYPE_BYTE_ARRAY_IPV4_ADDR 		"byte_array_ipv4_address"			
DATA_TYPE_BYTE_ARRAY_IPV6_ADDR 		"byte_array_ipv6_address"			
DATA_TYPE_BYTE 						"byte"								
DATA_TYPE_TRANSPORT_ADDR_IPV4_ADDR 	"transport_address_ipv4_address"

	SNMPv1v2cTransportAddressAccess {
		SNMPv1v2cTransportAddress 0.0.0.0(0);	 /* TLV: [53.2.1]*/
		SNMPv1v2cTransportMask 0.0.0.0(0);	 /* TLV: [53.2.2]*/
	}
		
DATA_TYPE_TRANSPORT_ADDR_IPV6_ADDR 	"transport_address_ipv6_address"

	SNMPv1v2cTransportAddressAccess {
		SNMPv1v2cTransportAddress 2001:558:0:0:0:0:0:0(0);	 /* TLV: [53.2.1]*/
		SNMPv1v2cTransportMask ffff:ffff:0:0:0:0:0:0(0);	 /* TLV: [53.2.2]*/
	}
		
DATA_TYPE_TRANSPORT_ADDR_INET_ADDR 	"byte_array_inet_transport_address"	
DATA_TYPE_MAC_ADDRESS "mac_address"									
									


