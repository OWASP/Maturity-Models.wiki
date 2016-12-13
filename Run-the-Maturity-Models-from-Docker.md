Here is how to run the [Maturity Models](https://github.com/OWASP/Maturity-Models) project from docker using DigitalOcean

1) In DigitalOcean UI click on 'Create Droplet'

![image](https://cloud.githubusercontent.com/assets/656739/21129049/4122f83a-c0f7-11e6-88e7-1ce3d24bd028.png)

2) click on 'One-click apps' and chose Docker 

![image](https://cloud.githubusercontent.com/assets/656739/21129073/685e3220-c0f7-11e6-8afd-941e3c583031.png)

3) chose a size (since the Maturity Models app is quite light weight, even the 5 USD month will work, I usually chose between the 20 to 40 USD per month, depending on how long the image will last)

![image](https://cloud.githubusercontent.com/assets/656739/21129115/a5786bee-c0f7-11e6-84a7-601637304e28.png)

4) pick a location close to you (in my case I chose London)

![image](https://cloud.githubusercontent.com/assets/656739/21129133/b7b10b86-c0f7-11e6-86a4-da165830e7aa.png)

5) create or select an SSH key (so that you can ssh into the box)

![image](https://cloud.githubusercontent.com/assets/656739/21129146/c8614e32-c0f7-11e6-96a7-57cc8fee1df8.png)

6) set a hostname and click on create

![image](https://cloud.githubusercontent.com/assets/656739/21129169/e14d991e-c0f7-11e6-8fd5-192d6df0701f.png)

7) It should take about 30 secs for it to be ready

![image](https://cloud.githubusercontent.com/assets/656739/21129184/f6a439a8-c0f7-11e6-8e3c-57ec956db751.png)

![image](https://cloud.githubusercontent.com/assets/656739/21129191/fec083a8-c0f7-11e6-8fe1-8a9b0b6a9ee3.png)

8) in the image page, copy it's IP address (in this case 46.101.8.29)

![image](https://cloud.githubusercontent.com/assets/656739/21129208/18a8219a-c0f8-11e6-906b-1d5660cbfb6f.png)

9) in an bash shell, ssh into it using ```ssh root@46.101.8.29```

![image](https://cloud.githubusercontent.com/assets/656739/21129237/48e87328-c0f8-11e6-941b-416cc7f6a7f6.png)

10) confirm that we have docker running

![image](https://cloud.githubusercontent.com/assets/656739/21129258/60eb3c8a-c0f8-11e6-8be9-5cb4bf9fcb1a.png)

11) run ```docker run -it -p 80:3000 diniscruz/maturity-models``` to pull and start the Maturity Models app

![image](https://cloud.githubusercontent.com/assets/656739/21129284/8537bd5c-c0f8-11e6-9bf8-fc12aac1e798.png)

after all images have been downloaded it should look like this

![image](https://cloud.githubusercontent.com/assets/656739/21129320/b6f59bac-c0f8-11e6-956d-b826a23a89f3.png)

and that's it

12) open http://46.101.8.29/ in browser and you should see the latest version of the Maturity Models project

![image](https://cloud.githubusercontent.com/assets/656739/21129339/ccf3846e-c0f8-11e6-964f-1d5dcea9167a.png)

![image](https://cloud.githubusercontent.com/assets/656739/21129358/dc90e948-c0f8-11e6-944d-ba6ffeffcbb7.png)

![image](https://cloud.githubusercontent.com/assets/656739/21129364/e79210a6-c0f8-11e6-9fb2-83345d3310d9.png)

13) Finally when you are done with that image go to the digital Ocean ui and click on destroy

![image](https://cloud.githubusercontent.com/assets/656739/21129469/98b5f3fc-c0f9-11e6-98bf-4052c04828db.png)


Note: if don't want to use the DigitalOcean UI, check out this cli I published a while back https://github.com/o2platform/digitalocean-cli