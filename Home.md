Welcome to the cisco-error-codes wiki! Here's everything you should know about Cisco ISE error codes that are commonly seen in our network telemetry. 

Error code “13036 Selected Shell Profile is DenyAccess”
Please check the authentication policy and authorization policy.
In the authorization policy, make sure you allow access in your policy via shell profile. If authentication fails then you will get deny access as well.
Please check out [ISE Device Administration (TACACS+)](https://community.cisco.com/docs/DOC-64031)
for detailed information how to configure ISE for TACACS+.

Error code “12938 Supplicant stopped responding to ISE after sending it the first inner EAP-GTC message”
Supplicant stopped responding to ISE after sending it the first inner EAP-GTC message
Verify that supplicant is configured properly to conduct a full EAP conversation with ISE. Verify that NAS is configured properly to transfer EAP messages to/from supplicant. Verify that supplicant or NAS does not have a short timeout for EAP conversation. Check the network that connects the Network Access Server to ISE. Verify that supplicant supports and has a properly configured inner EAP-GTC method and user/machine credentials.

Error code 13030 “TACACS+ authentication request missing a User name”
f you click the detail in your authentication error message, you should be able to find "Remote-Address" field which should tell you the remote IP.
If you did not see any IP in "Remote-Address" field, you might need to check the switch console/AUX port to see if something is connected to there, which might cause the issue. For example, garbage on an ASYNC line is being interpreted as a login attempt.

Error code 12703 “Failed to negotiate EAP because LEAP not allowed in the Allowed Protocols"
indicates that your network device is attempting to use the "Lightweight Extensible Authentication Protocol (LEAP)" for authentication, but this protocol is specifically blocked by the network settings, meaning it's not permitted within the allowed authentication methods on the device or network. To fix this you should check Network Settings:
•      Access your network device settings: Log in to your router, access point, or network management console where you can manage authentication protocols.
•      Review allowed EAP protocols: Navigate to the section where you can configure allowed EAP methods and ensure that LEAP is not selected.
•      Enable a secure alternative: If your device needs to use EAP, choose a more secure option like PEAP or EAP-TLS and configure it accordingly.
Potential causes for this error
Outdated device configuration:
If your network device has old settings, it might still be trying to use LEAP by default.
Misconfigured security policy:
A network administrator might have inadvertently blocked LEAP without realizing it.
Client device issue:
In some cases, the client device might be attempting to use LEAP even if the network doesn't allow it.

Error code 13078” Invalid TACACS+ authorization request packet - possibly malformed packet”
this is typically due to a mismatch of the shared secret. You might have a look at a similar discussion with some suggestions here.
https://community.cisco.com/t5/network-access-control/ise-2-6-0-156-patch-7-error-13078/td-p/4143326

Error code 12973 "EAP-TTLS failed SSL/TLS handshake after a client alert"
Check whether the proper server certificate is installed and configured for EAP in the Local Certificates page ( Administration > System > Certificates > Local Certificates ). Also ensure that the certificate authority that signed this server certificate is correctly installed in client's supplicant. Check the previous steps in the log for this EAP-TLS conversation for a message indicating why the handshake failed. Check the OpenSSLErrorMessage and OpenSSLErrorStack for more information. If you're using a public cert on the ise you can just publish the subject name of the EAP Certificate from ise.
If you're using a private cert there are options in a MDM/EMM for macOS to import trusted certificates and set them as trusted for the EAP Authentications.