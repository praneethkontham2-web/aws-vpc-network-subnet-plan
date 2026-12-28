# aws-vpc-network-subnet-plan
import ipaddress

subnets = [
    "10.128.12.0/26",
    "10.128.0.0/22",
    "10.128.12.192/27",
    "10.128.12.64/26",
    "10.128.4.0/22",
    "10.128.12.224/27",
    "10.128.12.128/26",
    "10.128.8.0/22",
    "10.128.13.0/27"
]

networks = [ipaddress.ip_network(s) for s in subnets]

for i, a in enumerate(networks):
    for b in networks[i+1:]:
        assert not a.overlaps(b)

print("All 9 subnets are non-overlapping!")
