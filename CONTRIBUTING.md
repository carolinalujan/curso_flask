# CONTRIBUTING

## how to run docker file locally

```
docker run --security-opt seccomp=unconfined -it -p 5005:5000 -w /app -v "$(pwd):/app" flask-smorest-api sh -c "flask run --host 0.0.0.0"
```

#about url in insomnia:
## https://curso-flask-eugp.onrender.com/ or
## http://127.0.0.1:5005