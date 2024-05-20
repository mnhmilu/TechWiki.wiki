swarm

| Topic | Commands | Remarks |
| --- | --- | --- |
|  |  |  |
| Join to stack | docker swarm join --token SWMTKN-1-03f08gx4rs0ow0r6ulahi2on1uzrd8kwh64fwfkk0ievxgqsrt-babh4y4mhs4sq4l2jm50t6pkq 192.168.0.121:2377 | from worker node run this to join 
To leave run docker swarm leave --force |
| General | docker node ls
docker service ls
docker stack ls
docker network ls
docker volume ls |  |
| Docker Stack Deploy / Remove | docker stack deploy -c docker-compose.yml my_wordpress

docker stack rm my_wordpress |  |
| Scale Up Service | docker service update --replicas 3 wordpress_service |  |
| Scale Down Old Node | # Drain the node (stop scheduling new tasks on it)
docker node update --availability drain old_worker
# Demote the node (remove it as an active worker)
docker node demote old_worker
# Remove the node from the swarm
docker node rm old_worker |  |
| Monitor Current Nodes | docker stats | CPU/ Memory / Storage |
| Clean up all docker container | docker stop $(docker ps -aq)
docker rm $(docker ps -aq) |  |
| Find uptime  of the linux | last -x -F shutdown
  last -x -F -n 3 shutdown
or
  journalctl --list-boots 
  clear
or
  uptime |  |
| Add Firewall rules | sudo ufw allow 2377/tcp
sudo ufw allow 7946/tcp
sudo ufw allow 7946/udp
sudo ufw allow 4789/udp
systemctl restart ufw
sudo ufw status numbered
sudo ufw delete <no>

 |  |
| Remove Docker Volume  | sudo systemctl stop docker
sudo systemctl stop docker.socket
sudo rm -rf  /var/lib/docker/volumes |  |
| Copy container Volume | docker cp 877018bbe228:var/www/html ./temp |  |
| Shift Backup Zip file from wordpress | docker ps 
copy contianer id 
docker cp . 869f11891367:var/www/html/wp-content/backup-migration/backups | wordpress plugin backup-migration |
| View logs  | docker service logs my_wordpress_nginx -f --tail 10 |  |
| Network Trouble Shoot | netstat -plntu | When you run the command netstat -plntu, you're asking for a list of listening TCP and UDP connections, along with the associated program names (if available) and numerical addresses. This can be useful for troubleshooting network-related issues or checking which ports are in use on your system. |