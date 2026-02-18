# Hadoop Cluster (Mac M3, Docker)

HDFS + YARN cluster on Apple Silicon via Docker.

## Quick start

```bash
docker compose up -d
```

Wait ~30–60s, then:

- **NameNode UI:** http://localhost:9870  
- **YARN UI:** http://localhost:8088  

```bash
docker exec -it namenode hdfs dfs -ls /
```

## Services

| Service | Role |
|---------|------|
| namenode | HDFS NameNode |
| datanode | HDFS DataNode |
| resourcemanager | YARN ResourceManager |
| nodemanager | YARN NodeManager |

Ports: `9870` (NameNode), `9000` (HDFS RPC), `8088` (YARN).

## Commands

```bash
docker compose up -d      # start
docker compose logs -f    # logs
docker compose down       # stop (keeps volumes)
docker compose down -v    # stop + remove volumes
```

## HDFS practice

Replace `YourName` with your name.

```bash
docker exec -it namenode hdfs dfs -mkdir -p /YourName
docker exec -it namenode bash -c 'echo "Hello from HDFS!" > /tmp/myfile.txt && hdfs dfs -put /tmp/myfile.txt /YourName/'
docker exec -it namenode hdfs dfs -ls /YourName
docker exec -it namenode hdfs dfs -cat /YourName/myfile.txt
docker exec -it namenode hdfs dfs -rm /YourName/myfile.txt
docker exec -it namenode hdfs dfs -rmdir /YourName
```
