# ROS 1 converter CustomMsg to PointCloud2

# Prerequisities
Your system need to have [Docker](https://www.docker.com/) installed.
Follow installation instruction for Linux / MacOS [here](https://docs.docker.com/engine/install/).
For Windows users, [Docker on WSL](https://docs.docker.com/desktop/features/wsl/) is recommended.

# Simlified instruction

## Step 1 (prepare code)
```shell
mkdir -p ~/hdmapping-benchmark
cd ~/hdmapping-benchmark
git clone https://github.com/MapsHD/livox_bag_aggregate.git --recursive
```

## Step 2 (build docker)
```shell
cd ~/hdmapping-benchmark/livox_bag_aggregate
docker build -t livox_bag_aggregate_noetic .
```

## Step 3 (run docker)
```shell
cd ~/hdmapping-benchmark/livox_bag_aggregate
chmod +x livox_bag.sh 
mkdir -p ~/hdmapping-benchmark/data
cd ~/hdmapping-benchmark/data
cp <downlad_folder>/reg-1.bag .
~/hdmapping-benchmark/livox_bag_aggregate/livox_bag.sh reg-1.bag .
```

## Step 4 (expected outcome)
'reg-1.bag-pc.bag' file should appear in '~/hdmapping-benchmark/data' folder

## Contact email
januszbedkowski@gmail.com
