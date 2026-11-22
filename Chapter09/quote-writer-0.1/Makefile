-include Makefile.overrides
-include ../../env

IMAGE ?= muhammadhashim24/quote-writer:0.1
FULL_IMAGE_TAG = "$(IMAGE)"

all: gen push

gen:
	strfile book-quotes.txt book-quotes.txt.dat

image:
	@echo "Building image $(FULL_IMAGE_TAG)"
	docker build -t $(FULL_IMAGE_TAG) ./

push: image
	docker push $(FULL_IMAGE_TAG)

kind-load: image
	@if kind get clusters 2>/dev/null | grep -qx "multi-node"; then \
		echo "Loading $(FULL_IMAGE_TAG) into kind cluster: multi-node"; \
		kind load docker-image $(FULL_IMAGE_TAG) --name multi-node; \
		kubectl config use-context kind-multi-node; \
	else \
		echo "Loading $(FULL_IMAGE_TAG) into default kind cluster"; \
		kind load docker-image $(FULL_IMAGE_TAG); \
	fi