.PHONY: node1 node2 node3 status clean

# One terminal per node. Start node1 first: the others join through it.
node1 node2 node3:
	./casper --config-path $@.yaml

status:
	curl http://localhost:7222/cluster

clean:
	rm -rf storage
