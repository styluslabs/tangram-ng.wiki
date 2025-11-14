Quickstart:

    wget https://download.openplanetdata.com/osm/planet/gol/v1/planet-latest.osm.gol
    wget https://github.com/styluslabs/geodesk-tiles/releases/download/tag-for-assets/ocean.gol
    git clone https://github.com/styluslabs/geodesk-tiles && git submodule update --init
    (cd geodesk-tiles && make)
    geodesk-tiles/build/Release/server planet-latest.osm.gol ocean.gol

Tiles served at http://...:8080/v1/{z}/{x}/{y}