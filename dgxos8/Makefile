PACKER ?= packer
ISO ?= ${DGXOS8_ISO_PATH}
CHECKSUM ?= ${DGXOS8_SHA256SUM}
PLATFORM ?= dgx_a100

.PHONY: all clean check-iso

all: dgxos8.tar.gz

dgxos8.tar.gz: check-iso clean
	sudo PACKER_LOG=1 ${PACKER} build \
		-var "dgxos8_iso=${ISO}" \
		-var "dgxos8_sha256sum=${CHECKSUM}" \
		-var "platform=${PLATFORM}" \
		dgxos8.json
	reset

check-iso:
	@if [ -z "${ISO}" ]; then \
		echo "Error: DGXOS8_ISO_PATH environment variable not set"; \
		echo "Please set DGXOS8_ISO_PATH to the path of your DGX OS 8 ISO"; \
		exit 1; \
	fi
	@if [ ! -f "${ISO}" ]; then \
		echo "Error: ISO file not found at ${ISO}"; \
		exit 1; \
	fi
	@if [ -z "${CHECKSUM}" ]; then \
		echo "Error: DGXOS8_SHA256SUM environment variable not set"; \
		echo "Please set DGXOS8_SHA256SUM to the SHA256 checksum of your ISO"; \
		echo "You can generate it with: sha256sum ${ISO}"; \
		exit 1; \
	fi

clean:
	sudo ${RM} -rf output-qemu dgxos8.tar.gz
