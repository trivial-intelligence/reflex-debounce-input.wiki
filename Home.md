Welcome to the pynecone-debounce-input wiki!

# Running the Example

The [example app](https://github.com/trivial-intelligence/pynecone-debounce-input/blob/main/example/example/example.py) provides a small demo of the library functionality.

* macOS 13.2.1
* python 3.10.10
* pynecone 0.1.24

```console
masen@asmbp21 scratch % git clone https://github.com/trivial-intelligence/pynecone-debounce-input.git
Cloning into 'pynecone-debounce-input'...
remote: Enumerating objects: 40, done.
remote: Counting objects: 100% (40/40), done.
remote: Compressing objects: 100% (28/28), done.
remote: Total 40 (delta 8), reused 38 (delta 7), pack-reused 0
Receiving objects: 100% (40/40), 14.66 KiB | 7.33 MiB/s, done.
Resolving deltas: 100% (8/8), done.
masen@asmbp21 scratch % cd pynecone-debounce-input/example 
masen@asmbp21 example % ls
assets			example			pcconfig.py		requirements.txt
masen@asmbp21 example % virtualenv .venv
created virtual environment CPython3.10.10.final.0-64 in 152ms
  creator CPython3Posix(dest=/Users/masen/code/scratch/pynecone-debounce-input/example/.venv, clear=False, no_vcs_ignore=False, global=False)
  seeder FromAppData(download=False, pip=bundle, setuptools=bundle, wheel=bundle, via=copy, app_data_dir=/Users/masen/Library/Application Support/virtualenv)
    added seed packages: pip==22.3.1, setuptools==65.6.3, wheel==0.38.4
  activators BashActivator,CShellActivator,FishActivator,NushellActivator,PowerShellActivator,PythonActivator
masen@asmbp21 example % . ./.venv/bin/activate
(.venv) masen@asmbp21 example % pip install -r requirements.txt 
Processing /Users/masen/code/scratch/pynecone-debounce-input
  Installing build dependencies ... done
  Getting requirements to build wheel ... done
  Preparing metadata (pyproject.toml) ... done
Collecting pynecone~=0.1.24
  Using cached pynecone-0.1.24-py3-none-any.whl (262 kB)
Collecting gunicorn<21.0.0,>=20.1.0
  Using cached gunicorn-20.1.0-py3-none-any.whl (79 kB)
Collecting psutil<6.0.0,>=5.9.4
  Using cached psutil-5.9.5-cp38-abi3-macosx_11_0_arm64.whl (246 kB)
Collecting cloudpickle<3.0.0,>=2.2.1
  Using cached cloudpickle-2.2.1-py3-none-any.whl (25 kB)
Collecting plotly<6.0.0,>=5.10.0
  Using cached plotly-5.14.1-py2.py3-none-any.whl (15.3 MB)
Collecting rich<13.0.0,>=12.6.0
  Using cached rich-12.6.0-py3-none-any.whl (237 kB)
Collecting uvicorn<0.21.0,>=0.20.0
  Using cached uvicorn-0.20.0-py3-none-any.whl (56 kB)
Collecting python-socketio<6.0.0,>=5.7.2
  Using cached python_socketio-5.8.0-py3-none-any.whl (56 kB)
Collecting python-multipart<0.0.6,>=0.0.5
  Using cached python_multipart-0.0.5-py3-none-any.whl
Collecting pydantic==1.10.2
  Using cached pydantic-1.10.2-cp310-cp310-macosx_11_0_arm64.whl (2.6 MB)
Collecting sqlmodel<0.0.9,>=0.0.8
  Using cached sqlmodel-0.0.8-py3-none-any.whl (21 kB)
Collecting redis<5.0.0,>=4.3.5
  Using cached redis-4.5.4-py3-none-any.whl (238 kB)
Collecting typer==0.4.2
  Using cached typer-0.4.2-py3-none-any.whl (27 kB)
Collecting watchdog<3.0.0,>=2.3.1
  Using cached watchdog-2.3.1-cp310-cp310-macosx_11_0_arm64.whl (90 kB)
Collecting websockets<11.0,>=10.4
  Using cached websockets-10.4-cp310-cp310-macosx_11_0_arm64.whl (97 kB)
Collecting fastapi<0.89.0,>=0.88.0
  Using cached fastapi-0.88.0-py3-none-any.whl (55 kB)
Collecting httpx<0.24.0,>=0.23.1
  Using cached httpx-0.23.3-py3-none-any.whl (71 kB)
Collecting typing-extensions>=4.1.0
  Using cached typing_extensions-4.5.0-py3-none-any.whl (27 kB)
Collecting click<9.0.0,>=7.1.1
  Using cached click-8.1.3-py3-none-any.whl (96 kB)
Collecting starlette==0.22.0
  Using cached starlette-0.22.0-py3-none-any.whl (64 kB)
Collecting anyio<5,>=3.4.0
  Using cached anyio-3.6.2-py3-none-any.whl (80 kB)
Requirement already satisfied: setuptools>=3.0 in ./.venv/lib/python3.10/site-packages (from gunicorn<21.0.0,>=20.1.0->pynecone~=0.1.24->pynecone-debounce-input==0.1->-r requirements.txt (line 1)) (65.6.3)
Collecting certifi
  Using cached certifi-2022.12.7-py3-none-any.whl (155 kB)
Collecting sniffio
  Using cached sniffio-1.3.0-py3-none-any.whl (10 kB)
Collecting httpcore<0.17.0,>=0.15.0
  Using cached httpcore-0.16.3-py3-none-any.whl (69 kB)
Collecting rfc3986[idna2008]<2,>=1.3
  Using cached rfc3986-1.5.0-py2.py3-none-any.whl (31 kB)
Collecting tenacity>=6.2.0
  Using cached tenacity-8.2.2-py3-none-any.whl (24 kB)
Collecting packaging
  Using cached packaging-23.1-py3-none-any.whl (48 kB)
Collecting six>=1.4.0
  Using cached six-1.16.0-py2.py3-none-any.whl (11 kB)
Collecting python-engineio>=4.3.0
  Using cached python_engineio-4.4.1-py3-none-any.whl (53 kB)
Collecting bidict>=0.21.0
  Using cached bidict-0.22.1-py3-none-any.whl (35 kB)
Collecting async-timeout>=4.0.2
  Using cached async_timeout-4.0.2-py3-none-any.whl (5.8 kB)
Collecting pygments<3.0.0,>=2.6.0
  Using cached Pygments-2.15.1-py3-none-any.whl (1.1 MB)
Collecting commonmark<0.10.0,>=0.9.0
  Using cached commonmark-0.9.1-py2.py3-none-any.whl (51 kB)
Collecting SQLAlchemy<=1.4.41,>=1.4.17
  Using cached SQLAlchemy-1.4.41-cp310-cp310-macosx_13_0_arm64.whl
Collecting sqlalchemy2-stubs
  Using cached sqlalchemy2_stubs-0.0.2a34-py3-none-any.whl (191 kB)
Collecting h11>=0.8
  Using cached h11-0.14.0-py3-none-any.whl (58 kB)
Collecting idna
  Using cached idna-3.4-py3-none-any.whl (61 kB)
Building wheels for collected packages: pynecone-debounce-input
  Building wheel for pynecone-debounce-input (pyproject.toml) ... done
  Created wheel for pynecone-debounce-input: filename=pynecone_debounce_input-0.1-py3-none-any.whl size=5064 sha256=fd6871b7d10505a58a6c40c1fd804bc13d22951238b195150beba43e83fc21fc
  Stored in directory: /Users/masen/Library/Caches/pip/wheels/7d/cf/b6/d42e07b575e96a635f28dc469923eb19f5cd51e258c189f11a
Successfully built pynecone-debounce-input
Installing collected packages: rfc3986, commonmark, websockets, watchdog, typing-extensions, tenacity, SQLAlchemy, sniffio, six, python-engineio, pygments, psutil, packaging, idna, h11, gunicorn, cloudpickle, click, certifi, bidict, async-timeout, uvicorn, typer, sqlalchemy2-stubs, rich, redis, python-socketio, python-multipart, pydantic, plotly, anyio, starlette, sqlmodel, httpcore, httpx, fastapi, pynecone, pynecone-debounce-input
Successfully installed SQLAlchemy-1.4.41 anyio-3.6.2 async-timeout-4.0.2 bidict-0.22.1 certifi-2022.12.7 click-8.1.3 cloudpickle-2.2.1 commonmark-0.9.1 fastapi-0.88.0 gunicorn-20.1.0 h11-0.14.0 httpcore-0.16.3 httpx-0.23.3 idna-3.4 packaging-23.1 plotly-5.14.1 psutil-5.9.5 pydantic-1.10.2 pygments-2.15.1 pynecone-0.1.24 pynecone-debounce-input-0.1 python-engineio-4.4.1 python-multipart-0.0.5 python-socketio-5.8.0 redis-4.5.4 rfc3986-1.5.0 rich-12.6.0 six-1.16.0 sniffio-1.3.0 sqlalchemy2-stubs-0.0.2a34 sqlmodel-0.0.8 starlette-0.22.0 tenacity-8.2.2 typer-0.4.2 typing-extensions-4.5.0 uvicorn-0.20.0 watchdog-2.3.1 websockets-10.4

[notice] A new release of pip available: 22.3.1 -> 23.1.1
[notice] To update, run: pip install --upgrade pip
```

Then something weird happened, since I have a global install of pynecone, the venv `pc` was not the default 🤔.

**So I had to deactivate and reactivate the virtualenv _after_ installation.**

```console
(.venv) masen@asmbp21 example % which pc
/opt/homebrew/bin/pc
(.venv) masen@asmbp21 example % deactivate
masen@asmbp21 example % . ./.venv/bin/activate         
(.venv) masen@asmbp21 example % which pc
/Users/masen/code/scratch/pynecone-debounce-input/example/.venv/bin/pc
```

Then just `pc init` to get the static assets ready and `pc run` to run the dev server.

```console
(.venv) masen@asmbp21 example % pc init && pc run
[19:11:04] Initializing the web directory.                                                                                                    console.py:30
           Finished Initializing: example                                                                                                     console.py:30
────────────────────────────────────────────────────────────────── Starting Pynecone App ──────────────────────────────────────────────────────────────────
────────────────────────────────────────────────────────────── Installing frontend packages ───────────────────────────────────────────────────────────────
bun install v0.5.5 (242dcea2)
bun add v0.5.5 (242dcea2)
─────────────────────────────────────────────────────────────────────── App Running ───────────────────────────────────────────────────────────────────────
$ next dev
ready - started server on 0.0.0.0:3000, url: http://localhost:3000
event - compiled client and server successfully in 1349 ms (757 modules)
wait  - compiling / (client and server)...
event - compiled client and server successfully in 308 ms (847 modules)
```

## Access the app on `http://localhost:8000`

https://user-images.githubusercontent.com/1524005/233885636-24985c0f-42fb-4947-b5d5-6c9beead5b8c.mov


