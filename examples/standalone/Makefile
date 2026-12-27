.PHONY: run health clean

run:
	./casper --config-path config.yaml

health:
	curl -i http://localhost:7222/readyz

clean:
	rm -rf storage
