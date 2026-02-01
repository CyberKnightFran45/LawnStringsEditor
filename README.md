# LawnStrings Editor

**LawnStrings Editor** is a cross-platform tool developed in **.NET MAUI** for managing text files used in some PopCap Games (such as PvZ and PvZ 2 and all their variants). 

It's an implementation of the TextHandler library, you can find its source [here](https://github.com/CyberKnightFran45/TextHandler/tree/main) and use it on your own projects as well

## General Menu Structure

The application is divided into three main modules:

## A. Local

The **Local** module allows you to work with files stored on the user's system. The interface displays a configuration panel and a set of operations that can be applied to one or more files.

### Available Operations

* **Sort Files:** reorganizes content by IDs, from A to Z (alphanumeric sensitive)

* **Convert Files:** transforms the file from one input format to another compatible format.

* **Compare Files:** analyzes differences between two files and detects new, missing, or modified text.

### Supported input formats

* `plaintext`
* `json list`
* `json map`
* `rton list`
* `rton map`

### Common settings

* **Input file:** base file on which the selected operation is applied.

### Conversion

* **Output format:** enabled only when conversion mode is active.

### Comparison

When comparison mode is enabled:

* **File to compare:** second file used as a reference.

* **Comparison mode:** defines the logic for detecting differences.

* **IDs to exclude:** list of text identifiers that are ignored during comparison.

---

## B. Server

The **Server** module allows you to interact with PvZ 2 China servers, either to download complete resources or to synchronize only new text by comparing it against a local file.

### Main functions

* Download files from official servers.
* Compare a local file against the server.
* Obtain only missing or new text.

### Resource types

* **Text:** textual content files.

* **Integrity manifest:** md5 hash

* **All:** complete download of available resources.

### Target server

* **Release**
* **Shipping**

### Output

* **Output folder:** directory where downloaded or generated resources are saved.

### Mode: Get new text

This mode enables additional options:

* **Output encoding:** allows you to define the final encoding of the generated file.

* **File to compare:** comparison between local file and server content.

* **IDs to exclude:** works the same as the local comparator.

#### Exclusion management

* Import a JSON file with a list of strings representing IDs to exclude.
* Export the list of visible exclusions to a JSON file

---

## C. Binaries

The **Binaries** module is designed to handle transport formats used by PvZ China servers, where text is usually encrypted and compressed.

### Functions

* **Encrypt:** converts plain text to its binary transport format.

* **Decrypt:** converts encrypted and compressed binary data to readable text.
