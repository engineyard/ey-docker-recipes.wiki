# etcd

```ruby
directory "/data/etcd/data" do
  recursive true
  action :create
  owner 1000
  group 1000
  mode 0755
end

docker_image "etcd" do
  repo "quay.io/coreos/etcd"
  action :pull
end

host_ip = node[:ec2][:local_ipv4]
docker_container "etcd" do
  repo "quay.io/coreos/etcd"
  port ["4001:4001", "2380:2380", "2379:2379"]
  volumes ["/data/etcd/data:/var/etcd", "/usr/share/ca-certificates/:/etc/ssl/certs"]
  command "etcd -name etcd0 -data-dir /var/etcd/etcd0.etcd -advertise-client-urls http://#{host_ip}:2379,http://#{host_ip}:4001 -listen-client-urls http://0.0.0.0:2379,http://0.0.0.0:4001 -initial-advertise-peer-urls http://#{host_ip}:2380 -listen-peer-urls http://0.0.0.0:2380 -initial-cluster-token etcd-cluster-1 -initial-cluster etcd0=http://#{host_ip}:2380 -initial-cluster-state new"
  restart_policy 'always'
  action :run
end
```

The container saves the etcd data to `/var/etcd/etcd0.etcd` inside the container which maps to `/data/etcd/data/etcd0.etcd` on the utility instance.