create environment; `conda env create --name yourEnvName -f environment.yml`.

To Manually install pytorch run:
    `conda install pytorch torchvision cudatoolkit=10.2 -c pytorch` for cuda 10.2 on windows and linux and 
    `conda install pytorch torchvision -c pytorch` on mac

This template uses pre-commit. To setup pre-commit run `pre-commit install`. This will create a pre-commit git hook that runs black, flake8, and unnittest.