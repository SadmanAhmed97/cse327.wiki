# DOCUMENTATION TOOLS

<br/>For our project, which is an e-commerce website we are using the Django framework. Since Django and python are closely related, we will be using Sphinx as our documentation generator. 
The following features should be highlighted:
<br/>
<br/>•	Output formats: HTML (including Windows HTML Help), LaTeX (for printable PDF versions), ePub, Texinfo, manual pages, plain text
<br/>•	Extensive cross-references: semantic markup and automatic links for functions, classes, citations, glossary terms and similar pieces of information
<br/>•	Hierarchical structure: easy definition of a document tree, with automatic links to siblings, parents and children
<br/>•	Automatic indices: general index as well as a language-specific module indices
<br/>•	Code handling: automatic highlighting using the Pygments highlighter
<br/>•	Extensions: automatic testing of code snippets, inclusion of docstrings from Python modules (API docs), and more
<br/>•	Contributed extensions: more than 50 extensions contributed by users in a second repository; most of them installable from PyPI
Sphinx uses restructured Text as its markup language, and many of its strengths come from the power and straightforwardness of restructured Text and its parsing and translating suite, the Docutils.
  
## Installing Sphinx
Install Sphinx, either from a distribution package or from PyPI with

$ pip install Sphinx

## Setting up the documentation sources
The root directory of a Sphinx collection of reStructuredText document sources is called the source directory. This directory also contains the Sphinx configuration file conf.py, where you can configure all aspects of how Sphinx reads your sources and builds your documentation. [1]

Sphinx comes with a script called sphinx-quickstart that sets up a source directory and creates a default conf.py with the most useful configuration values from a few questions it asks you. Just run

$ sphinx-quickstart
and answer its questions. (Be sure to say yes to the “autodoc” extension.)

## Defining document structure
Let’s assume you’ve run sphinx-quickstart. It created a source directory with conf.py and a master document, index.rst (if you accepted the defaults). The main function of the master document is to serve as a welcome page, and to contain the root of the “table of contents tree” (or toctree). This is one of the main things that Sphinx adds to reStructuredText, a way to connect multiple files to a single hierarchy of documents.

## Adding content
In Sphinx source files, you can use most features of standard reStructuredText. There are also several features added by Sphinx. For example, you can add cross-file references in a portable way (which works for all output types) using the ref role.

## Running the build
Now that you have added some files and content, let’s make a first build of the docs. A build is started with the sphinx-build program, called like this:

$ sphinx-build -b html sourcedir builddir

However, sphinx-quickstart script creates a Makefile and a make.bat which make life even easier for you: with them you only need to run

$ make html
