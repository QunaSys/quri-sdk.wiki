QURI Parts is licensed under Apache License 2.0 and we periodically check QURI Parts has no dependencies with licenses incompatible with Apache License 2.0.
The check is done by [a GitHub Actions workflow](https://github.com/QunaSys/quri-parts/blob/main/.github/workflows/licensed.yml) using [github/licensed](https://github.com/github/licensed).
The check occasionally fails since licensed cannot automatically detect licenses of some packages. In that case we need to update license information manually.

1. Install [github/licensed](https://github.com/github/licensed). Licensed v3 is currently used in the GitHub Actions workflow.
2. Create a Python venv: `python -m venv venv; . venv/bin/activate`
3. Update pip and setuptools to latest versions: `pip install -U pip setuptools`
4. Install all QURI Parts packages: `pip install -e packages/*`
5. Collection license information of dependencies: `licensed cache`
6. Check license information of dependencies: `licensed status`
7. Examine the error message. Example:
    ```
    * quri-parts.pip.matplotlib
      version: 3.7.0, filename: /.../quri-parts/.licenses/pip/matplotlib.dep.yml, license: other, allowed: false
        - license needs review: other
    ```
    In this case, licensed could not detect the license of matplotlib (it is shown as `license: other`). The license file `.licenses/pip/matplotlib.dep.yml` needs to be updated manually. The file already exists in the repository so we can see the diff:
    ```bash
    $ git diff .licenses/pip/matplotlib.dep.yml
    diff --git a/.licenses/pip/matplotlib.dep.yml b/.licenses/pip/matplotlib.dep.yml
    index e10e9ae..0c39d67 100644
    --- a/.licenses/pip/matplotlib.dep.yml
    +++ b/.licenses/pip/matplotlib.dep.yml
    @@ -1,10 +1,10 @@
     ---
     name: matplotlib
    -version: 3.6.3
    +version: 3.7.0
     type: pip
     summary: Python plotting package
     homepage: https://matplotlib.org
    -license: psf-2.0
    +license: other
     licenses:
     - sources: LICENSE
       text: |-
    @@ -214,29 +214,6 @@ licenses:
         OF LIABILITY, WHETHER IN \nCONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE
         OR OTHERWISE) \nARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED
         OF THE \nPOSSIBILITY OF SUCH DAMAGE.\n"
    -- sources: LICENSE_QHULL
    -  text: "                    Qhull, Copyright (c) 1993-2020\n                    \n
    -    (Some deleted text continues)
    ```
    The update on the license text is only removal of some bundled libraries, so we can safely ignore it.
    The `license` line in the file needs to be fixed:
    ```
    license: other
    ↓
    license: psf-2.0
    ```
8. If the license file does not exist in the repository yet, you need to examine license of the package, edit the license file and commit it. Note that since the directory `.licenses` is specified in `.gitignore`, you need to use `-f` flag when git adding the file:
    ```
    git add -f .licenses/pip/matplotlib.dep.yml
    ```
9. Check license information of dependencies again and check the error is gone: `licensed status`
10. Commit the updated license files
11. (Cleanup) Leave the venv and delete it: `deactivate; rm -rf venv`