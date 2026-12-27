.PHONY: certs node1 node2 node3 status clean

# `make certs` once, then one terminal per node. Start node1 first: the others join through it.
node1 node2 node3:
	./casper --config-path $@.yaml

status:
	curl --cacert certs/ca.crt https://localhost:7222/cluster

# A throwaway CA and one certificate per node, for localhost and the
# Docker Compose service names. The keys are readable by the container's user.
certs:
	mkdir -p certs
	openssl req -x509 -newkey rsa:2048 -sha256 -days 365 -nodes \
		-keyout certs/ca.key -out certs/ca.crt -subj "/CN=casper-example-ca" \
		-addext "basicConstraints = critical, CA:TRUE" \
		-addext "keyUsage = critical, keyCertSign, cRLSign"
	printf 'subjectAltName=IP:127.0.0.1,DNS:localhost,DNS:node1,DNS:node2,DNS:node3\nextendedKeyUsage=serverAuth,clientAuth\n' > certs/node.ext
	for n in 1 2 3; do \
		openssl req -newkey rsa:2048 -nodes -subj "/CN=casper-node$$n" \
			-keyout certs/node$$n.key -out certs/node$$n.csr && \
		openssl x509 -req -in certs/node$$n.csr -days 365 -sha256 \
			-CA certs/ca.crt -CAkey certs/ca.key -CAcreateserial \
			-extfile certs/node.ext -out certs/node$$n.crt || exit 1; \
	done
	chmod 644 certs/node*.key

clean:
	rm -rf storage certs
