docker build -t lowlat .\
docker run --rm -it -v "$PWD":/src lowlat        # drops you into a shell\
\# Build e.g Chapter4\
cd Chapter4 && bash build.sh && bash run_examples.sh
