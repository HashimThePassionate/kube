-include Makefile.overrides
-include ../../env

IMAGE ?= muhammadhashim24/static-http-server:0.1
FULL_IMAGE_TAG = "$(PREFIX)$(IMAGE)"

PLATFORM=linux/amd64

all: push

build:
	@echo "Building go binaries"
	@DOCKER_BUILDKIT=1 docker build app/ --target bin --output app/bin/ --platform ${PLATFORM}

image: build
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