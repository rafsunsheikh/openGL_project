# Build the Parliament Bhaban scene without Code::Blocks.
# macOS uses the system OpenGL and GLUT frameworks.
# Linux needs freeglut (for example: sudo apt install freeglut3-dev).

CXX ?= g++
CXXFLAGS ?= -Wall -O2

UNAME := $(shell uname -s)
ifeq ($(UNAME),Darwin)
  LIBS = -framework OpenGL -framework GLUT
else
  LIBS = -lglut -lGLU -lGL
endif

parliament: main.cpp
	$(CXX) $(CXXFLAGS) -o $@ main.cpp $(LIBS)

run: parliament
	./parliament

clean:
	rm -f parliament

.PHONY: run clean
